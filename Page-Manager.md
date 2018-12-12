Page Manager is an essential part of IMA.js. It's something like a puppeteer that manipulates with pages and views. Once a router matches URL to one of route's path the page manager takes care of the rest.

## Managing process

If the new matched route has [`onlyUpdate` option](https://github.com/seznam/IMA.js-skeleton/wiki/Routing#4-options) set to `true` and the controller and view hasn't changed changed the route transition is dispatched only through [`update` method](https://github.com/seznam/IMA.js-skeleton/wiki/Controller-lifecycle#update--client) of the controller.

In every other case the manager goes through it's full process:

#### 1. Unload previous controller and extensions

To make room for the new, manager has to get rid of the old controller and extensions. First calls [`deactivate` method](https://github.com/seznam/IMA.js-skeleton/wiki/Controller-lifecycle#deactivate--client) on every extension registered in the old controller and then the same method on the controller itself.
Same process follows with [`destroy` method](https://github.com/seznam/IMA.js-skeleton/wiki/Controller-lifecycle#destroy--client).

#### 2. Clear state and unmount view

After unloading controller and extensions the page state is cleared and view (starting from [ManagedRootView](https://github.com/seznam/IMA.js-skeleton/wiki/Rendering-process#managedrootview)) is unmounted. However if the [DocumentView](https://github.com/seznam/IMA.js-skeleton/wiki/Rendering-process#documentview), [ViewAdapter](https://github.com/seznam/IMA.js-skeleton/wiki/Rendering-process#viewadapter) and [ManagedRootView](https://github.com/seznam/IMA.js-skeleton/wiki/Rendering-process#managedrootview) are the same for the new route the view is cleared rather then unmounted. This way you can achieve component persistency.

#### 3. Loading new controller and extensions

After the manager is done with clearing previous resource it initialises the new ones. First the [`init` method](https://github.com/seznam/IMA.js-skeleton/wiki/Controller-lifecycle#init--serverclient) is called on controller then on every extension (Extension may [be initialised](https://github.com/seznam/IMA.js-skeleton/wiki/Extensions#how-to-use-extensions) during the controllers `init` method call).

When the initialisation is complete manager starts loading resources via `load` method of the controller and extensions. For detailed explanation see the [`load` method documentation](https://github.com/seznam/IMA.js-skeleton/wiki/Controller-lifecycle#load-serverclient).

#### 4. Rendering new view

After the `load` method has been called a view for the controller is rendered. It doesn't matter if all promises returned by the `load` method have been resolved. The process of handling promises is described in the [`load` method documentation](https://github.com/seznam/IMA.js-skeleton/wiki/Controller-lifecycle#load-serverclient).  Following rendering process is described on a page [Rendering process](https://github.com/seznam/IMA.js-skeleton/wiki/Rendering-process) and [View & Components](https://github.com/seznam/IMA.js-skeleton/wiki/Views-&-Components).

## Intervene into the process

It's possible for you to intervene into the process before it starts and after it finished. One way is to listen to [`BEFORE_HANDLE_ROUTE`](https://github.com/seznam/IMA.js-skeleton/wiki/Events#before_handle_route) and [`AFTER_HANDLE_ROUTE`](https://github.com/seznam/IMA.js-skeleton/wiki/Events#after_handle_route) dispatcher events. However from inside event listeners you cannot intercept or modify the process. For this purpose we've introduced PageManagerHandlers in [v16](https://github.com/seznam/IMA.js-core/releases/tag/0.16.0)

### PageManagerHandlers

PageManagerHandler is a simpler class that extends `ima/page/handler/PageHandler` and contains 4 methods:

#### `init()`
For purpose of initialising.

#### `handlePreManagedState()`
This method is called before the page manager start tanking any action. It receives 3 arguments `managedPage`, `nextManagedPage` and `action`. Each of the "managed page" arguments has following shape: 
```javascript
{{
    controller: ?(string|function(new: Controller)),
    controllerInstance: ?Controller,
    decoratedController: ?Controller,
    view: ?React.Component,
    viewInstance: ?React.Element,
    route: ?Route,
    options: ?RouteOptions,
    params: ?Object<string, string>,
    state: {
        activated: boolean
    }
}}
```
and finally the action is an object describing what triggered the routing if a `PopStateEvent` triggered the routing the action object will look like this `{ type: 'popstate', event: PopStateEvent }` otherwise the `event` property will contain `MouseEvent` (e.g. clicked on a link) and `type` property will have value `'redirect'` or `'click'`.

#### `handlePostManagedState()`

`TODO`

#### `destroy()`
For purpose of destructing

