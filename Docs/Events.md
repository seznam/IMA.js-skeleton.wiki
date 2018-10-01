Major part of development in JavaScript relies on events. It's easy solution to
notify distant instances or React elements scattered across the DOM tree.

To ease the pain that comes with events, IMA.js provides a two utilities that
take care of firing and receiving events. Each one with a different style.

## EventBus
The `ima/event/EventBus` allows your UI components to emit custom DOM events
that naturally propagate through the DOM tree representing the tree of your UI
components.

This is used to notify the parent components of user interaction with
custom controls in your UI, or to notify the page Controller itself.

The custom events may have any name and carry arbitrary data that are not
restricted to JSON-serializable values.

`EventBus` can be used in View and Components via `fire()` method that is
inherited from `ima/page/AbstractComponent`.

```javascript
// app/component/expandable/ExpandLink.jsx

onSearch(event) {
	const { expandableId } = this.props;
	this.fire('expand', { expandableId });
}

render() {
	return (
		<button onClick = { event => this.onExpand(event) }>
			{ this.props.children }
		</button>
	);
}
```

The opposite for the `fire()` method is `listen()` and `unlisten()`. First
argument for the `listen()` and `unlisten()` method is an element the listener
will be bound to. It can be either DOM element or a React Component that is
mounted in the DOM tree.

```javascript
// app/component/expandable/ExpandableWrapper.jsx

constructor() {
	this._expandListener = this._expandWrapper.bind(this);
}

componentDidMount() {
	this.listen(this, 'expand', this._expandListener);
}

componentWillUnmount() {
	this.unlisten(this, 'expand', this._expandListener);
}

_expandWrapper(event) {
	if (event.data.expandableId !== this.expandableId) {
		return; // this expand event is not meant for us.
	}

	// Do to propagate the event further.
	event.stopPropagation();

	// Do the expand!
}

render() {
	return (
		<div className = 'expandWrapper'>
			// ...
			<ExpandLink expandableId = { this.expandableId }>
				See more
			</ExpandLink>
		</div>
	)
}

```

Furthermore, the Controllers can easily listen for the events dispatched using
the `EventBus` *(unless the propagation of the event is stopped by a component
half the way)* by declaring event listener methods.

An event listener method is a method of a controller named by the first-letter
capitalized event name with the `on` prefix, for example the `formSubmitted`
event can be listened for by defining the `onFormSubmitted()` method on your
controller.

The first argument passed into the controller's event listener method will be
the event data, **not the event object itself**, as manipulating the event object
once it reaches the controller is pointless.

## Dispatcher
The obvious limitation of the `ima/event/EventBus` API is that it only allows
to create events that propagate up the tree of the UI components. The common
way to propagate event in other directions, or to other parts of the UI, or
from the controller to the UI is using the `app/event/Dispatcher` API.

Accessing Dispatcher in Controllers is easy with [Dependency Injection](Object-Container#1-dependency-injection).

To access Dispatcher from Views and Components you should register it
under `$Utils` constant in `app/config/bind.js`.

```javascript
// app/config/bind.js
import Dispatcher from 'ima/event/Dispatcher';

export let init = (ns, oc, config) => {
	// ...
	oc.constant('$Utils', {
		$Dispatcher: oc.get(Dispatcher),
		// ...
	});
}
```

The Dispatcher allows any UI component and controller to register and deregister
event listeners for arbitrarily named events using `listen()` and `unlisten()`
methods and fire these events with arbitrary data using `fire()` method.

Events propagate directly to the registered event listeners with no way to stop
their propagation.

```javascript
// app/component/image/Image.jsx

onImageClick(event) {
	event.preventDefault();

	const { image } = this.props;
	this.utils.$Dispatcher.fire('showLightbox', { image });
}
```

```javascript
// app/component/lightbox/Lightbox.jsx

componentDidMount() {
	this.utils.$Dispatcher.listen('showLightbox', this.onLightboxShot, this);
}

componentWillUnmount() {
	this.utils.$Dispatcher.unlisten('showLightbox', this.onLightboxShot, this);
}

onLightboxShot(data) {
	// ...
}
```

Note that events distributed using the Dispatcher are useful only in very
specific use-cases, so the Dispatcher logs a warning to the console if there
are no listeners registered for the fired event in order to notify you of
possible typos in event names.

## Built-in events


