As you may have noticed when a [route is registered](Routing#3-controller-and-view),
a constructor of Controller and View is given as a 3rd and 4th argument.
Controller takes care of loading and managing the data while View is a
presentation for the data loaded by the Controller.

## Organizing Views

A good spot to place a view file is next to a controller file - that is:
```
app/page/<name-of-the-page>/
 ├─ SomeController.js
 ├─ SomeView.jsx
 └─ someView.less
```

To structure your views easily you can split your views into a smaller components
that can also be reused in other views. Those smaller component are then included
and used as any other react component. Components should be
placed into a `app/component/` directory.

```
app/page/component/
 ├─ document/
 |   └─ DocumentView.jsx
 ├─ header/
 |   ├─ Header.jsx
 |   └─ header.less
 └─ searchBar/
     ├─ SearchBar.jsx
     └─ searchBar.less
```

## Rendering Views

Views are just a React components that receive page state as props, that means you
can freely use internal component state and any React lifecycle methods as you
wish. 

An element that is returned from the `render` method is appended to the 
`ManagedRootView`, `ViewAdapter` and then `DocumentView` on the **server side**
and send as a plain HTML markup to the client where it's hydrated with it's
former state.

When a route change occurs on a **client side** and...
- ...only route parameters has changed, route was registered with the `onlyUpdate`
flag set to `true` and Controller has `update` method defined. In this case the
View receives new props (page state) and should react to them accordingly.
- ...the current view is different from the new one then the rendered view is
replaced with a newly rendered view.

### Route parameters in View

In ideal case Views should only display data loaded in Controller and not even
care about route parameters. But as nothing is ever ideal we've added [`params`
object](Routing#2-route-path-and-parameters) to the View props for you.

```
// app/config/routes.js
router.add('user-detail', '/user/:userId', UserController, UserView);
router.add('user-edit', '/user/:userId/edit', UserEditController, UserEditView);

// app/page/user-detail/UserView.jsx
const { userId } = this.props.params;

const userLink = this.link('user-edit', { userId });
<a href = { userLink }>
```

This example ensures that the link to `user-edit` page is functional 
immediately when a user navigates to `user-detail` page. Otherwise the link would
be functional only after the user-loading promise has been resolved.

## Communication between Views and Controllers

It's clear that data obtained in a Controller are passed down to a View and thus
affecting how the rendered View looks and what it displays. A problem arises when
a View wants to tell Controller to load or change something. The solution to this
are event handling utils **EventBus** and **Dispatcher**.

### EventBus
The `ima/event/EventBus` API allows your UI components to emit custom DOM events
that naturally propagate through the DOM tree representing the tree of your UI
components.

This is usually used to notify the parent components of user interaction with
custom controls in your UI, or to notify the page controller itself.

The custom events may have any name and carry arbitrary data that are not
restricted to JSON-serializable values.

Furthermore, the controllers can easily listen for the events dispatched using
the EventBus (unless the propagation of the event is stopped by a component
half the way) by declaring event listener methods.

An event listener method is a method of a controller named by the first-letter
capitalized event name with the `on` prefix, for example the `formSubmitted`
event can be listened for by defining the `onFormSubmitted()` method on your
controller.

The first argument passed into the controller's event listener method will be
the event data, not the event object itself, as manipulating the event object
once it reaches the controller is pointless.

### Dispatcher
The obvious limitation of the `ima/event/EventBus` API is that it only allows
to create events that propagate up the tree of the UI components. The common
way to propagate event in other directions, or to other parts of the UI, or
from the controller to the UI is using the `app/event/Dispatcher` API.

The Dispatcher allows any UI component and controller to register and deregister
event listeners for arbitrarily named events and fire these events with
arbitrary data.

Events propagate directly to the registered event listeners with no way to stop
their propagation.

Note that events distributed using the Dispatcher are useful only in very
specific use-cases, so the Dispatcher logs a warning to the console if there
are no listeners registered for the fired event in order to notify you of
possible typos in event names.


