# Writing posts

To write new posts, we need to address several issues:

- notifying the controller that the user submitted the new post
- pretending to send the post to our server via HTTP (remember, we don't have
  an actual REST API backend)
- waiting for our post to be saved
- showing the updated list of posts

We want the controller to handle submitting posts to the guest book in our
application instead of the `postingForm` component to maintain a single
"source of truth" in our application. This should be the case of all
information that is related to the page as a whole. Local information (for
example starting music playback when the user clicks the play button of some
player component) may remain stored within the component itself, as it is not
important to the overall state of the page.

We'll use another IMA.js service to notify the controller that the user
submitted a new post - the event bus. In case you did not read details about
communication between the controller and the view, the event bus is an internal
event system, built on top of DOM events, used for communication like this.

First update the `<form ...` markup in the view of our `postingForm` component
(`app/component/postingForm/view.jsx`) by adding an `onSubmit` event listener:

```xml
<form action='' method='post' onSubmit={this._onSubmit.bind(this)}>
```

Next we need references to our form inputs:

```xml
<input
    id='postForm-name'
    className='form-control'
    type='text'
    name='name'
    ref='author'
    placeholder='Your name'/>
...
<textarea
    id='postForm-content'
    className='form-control'
    name='post'
    ref='content'
    placeholder='What would you like to tell us?'>
</textarea>
```

Now create the `_onSubmit()` method in the view component:

```javascript
_onSubmit(event) {
  var authorInput = this.findDOMNode(this.refs.author);
  var contentInput = this.findDOMNode(this.refs.content);
  
  this.utils.$EventBus.fire(this.findDOMNode(), 'postSubmitted', {
    author: authorInput.value,
    content: contentInput.value
  });

  authorInput.value = '';
  contentInput.value = '';

  event.preventDefault();
}
```

We get the reference to the event bus and fire the `postSubmitted` event with
the form data as the event data, clear the form, and finally we prevent the
browser from submitting the form to the server.

The `this.findDOMNode()` method is a short-hand for calling the
`React.findDOMNode()` method. The `this.utils` property is set to the view
utils - various objects, data and services that are useful for rendering the
UI. The value returned by `this.utils` is configurable in the
`app/config/bind.js` configuration file and is represented by the constant
`$Utils`.

Unfortunately, the view utils cannot be easily propagated through the tree of
your UI components before they are rendered, so it needs to be done manually.
Open the `app/page/home/view.jsx` view file and update the `PostingForm` line:

```xml
<PostingForm $Utils={this.utils}/>
```

This will bind the view utils we receive to our page view to the posting form's
properties (the `this.utils` is actually a short-hand for `this.props.$Utils`).

Now we need a way to capture the event in our home page controller, so open up
the home controller (the `app/page/home/controller.js` file) and add the
following method:

```javascript
onPostSubmitted(eventData) {
  // TODO
}
```

The IMA.js will automatically invoke this method when the `postSubmitted` event
occurs. For details on how this mechanism works, please reffer to the
**Emiting events using the EventBus** section of the third chapter of this
tutorial.

Notice that our `onPostSubmitted` event listener is a public method. This is
because it represents the (event) interface for the view components.

Before we will fill our `onPostSubmitted` event listener with content however,
we need to update our post model classes first.

Open the post factory class (`app/model/post/factory.js`) and add the
following method for creating a single post:

```javascript
createEntity(entityData) {
  return new Entity(entityData);
}
```

Since we don't like to repeat ourselves, update the `return` statement in the
`createList()` method as well:

```javascript
return entities.map(entityData => this.createEntity(entityData));
```

Now add the following method for creating new posts to the post resource
(`app/model/post/resource.js`):

```javascript
createPost(postData) {
  return this._http
    .post('http://localhost:3001/static/api/posts.json', postData)
    .then(createdPostData => this._factory.createEntity(createdPostData));
}
```

This method accepts a plain object containg the new post data and submits them
to the server using an HTTP POST request. The `http.post()` method sends the
HTTP POST request and returns a promise that resolves to the server's response
with the response body parsed as JSON. We then use the server response to
create a post entity.

Next we need to create a method for creating posts in our post service
(`app/model/post/service.js`):

```javascript
createPost(postData) {
  postData.id = null;
  return this._resource.createPost(postData);
}
```

This method sets the `id` field to `null` as it is expected for posts that were
not created yet (the post IDs should be generated by our backend) and uses the
post resource to create the post. The method returns a promise that resolves to
the post entity representing the created post.

With that in place, we can now fill in the contents of the `onPostSubmitted()`
event listener in the home page controller (`app/page/home/controller.js`):

```javascript
this._postService.createPost(eventData)
  .then(() => this._postService.getPosts())
  .then(posts => this.patchState({ posts }));
```

This snippet calls the `createPost()` method with our event data, waits for the
post to be created, then requests the current list of posts from the post
service and updates the `posts` field in the view's state using the
`patchState()` method. The `patchState()` method is the preferred way of
updating the state as it sets only the fields of the state that are present in
the provided state object without modifying the rest.

Now that everything is wired up, we can start submitting new posts, right?
Well, not so fast. Remember, we do not have an acutal REST API backend, so the
HTTP POST request will fail and no new post will be created.

Since we don't want to implement an actual backend, we will work around this
issue by implementing a [mock](http://en.wikipedia.org/wiki/Mock_object) HTTP
utility that fetches the posts from the server and then acts as if sending
subsequent requests to the server while managing our state (the created posts)
locally and creating responses on spot without any actual communication with
the server. This approach is usefull for both tests and our simple tutorial.

To create our HTTP mock create the `app/mock` directory and the
`app/mock/http.js` file with the following content:

```javascript
import HttpAgent from 'imajs/client/core/http/agent.js';

const GET_DELAY = 70; // milliseconds

const POST_DELAY = 90; // milliseconds

export default class MockHttpAgent extends HttpAgent {
  constructor(proxy, cache, cookie, config) {
    super(proxy, cache, cookie, config);

    this._posts = null;
  }

  get(url, data) {
    if (!this._posts) {
      return super.get(url, data).then((response) => {
        this._posts = response.body;

        return {
          body: this._posts.map(post => Object.assign({}, post))
        };
      });
    }

    return new Promise((resolve) => {
      setTimeout(() => {
        resolve({
          body: this._posts.map(post => Object.assign({}, post))
        });
      }, GET_DELAY);
    });
  }

  post(url, data) {
    if (!this._posts) {
      return this
        .get(url, {})
        .then(() => this.post(url, data));
    }

    return new Promise((resolve) => {
      setTimeout(() => {
        var clone = Object.assign({}, data);

        clone.id = this._posts[0].id + 1;
        this._posts.unshift(clone);

        resolve({
          body: Object.assign({}, clone)
        });
      }, POST_DELAY);
    });
  }
}

```

Let's take this class apart and take a look at what it does. We extend the
`Core.Http.Agent` class which is the HTTP agent utility provided by IMA.js,
so we need to obtain its dependencies in our constructor
(`proxy, cache, cookie, config`) and pass it to the super-constructor.

Next we set up the `_posts` field that we'll use to keep track of all posts.

The `get()` method checks whether we already have the posts fetched from the
server, and, if we don't, it uses the super-implementation to fetch them and
store them in the `_posts` field. If the posts have already been fetched, the
method returns a promise that resolves to a clone of the posts after the
configured delay.

The `post()` method checks whether we already have the posts fetched from the
server, and, if we don't, it fetches them using the `get()` method and then
calls itself again. If we already have the posts fetched, the method clones the
data passed to it in parameters, generates an ID, stores the new record as the
first element of the `_posts` array while shifting the rest of the posts and
resolves the returned promise after the configured delay.

We included the delays in our `get()` and `post()` methods to simulate the
latency imposed by a real networking. Also notice how we always clone the data
we receive before storing them internally and return only clones of the our
internal posts storage. This is to emulate the server behavior reliably, so
that new posts won't modify previously returned post arrays and later
modifications of data passed to or received from our mock server won't modify
the internal state or data returned by other calls to our methods.

With our mock implemented, next we need to add our mock to our application
build, so open the `app/build.js` and add the following line after the
`'./app/model/**/*.js',` line:

```javascript
'./app/mock/**/*.js',
```

To plug our HTTP mock into our application, we need to update the
`app/config/bind.js` a little more. First import the mock:

```javascript
import MockHttp from 'app/mock/http.js';
```

Next add the following line at the beginning of the exported `init` callback:

```javascript
oc.inject(MockHttp, ['$HttpProxy', '$Cache', '$CookieStorage', '$HTTP_CONFIG']);
```

And update the dependencies of the `PostResource`:

```javascript
[MockHttp, PostFactory]
```

Go ahead and check the result in the browser, you will now be able to write new
posts to our guestbook (which will disappear once you reload the page, since we
keep the posts only in our HTTP mock).

# Conclusion

If all went well, you are currently in front of a finished application. I hope
you liked the journey and are happy with what you've learned here.

If you see any improvements that could be made to this tutorial, or have found
any mistakes, please let us know.

I bid you farewell!
