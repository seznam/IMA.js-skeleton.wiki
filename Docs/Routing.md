Routing is an essential part of every application that displays multiple pages. It allows to develop each part of an application separately and add new parts instantly. As it happens to be in MVC frameworks, each route targets specific controller which takes control over what happens next after a route is matched.

## Setting up Router

All routes in IMA.js are registered inside the `init` function in `app/config/routes.js`.

```javascript
import RouteNames from 'ima/router/RouteNames';
import HomeController from 'app/page/home/HomeController';
import HomeView from 'app/page/home/HomeView';

// ...

export let init = (ns, oc, config) => {
    const router = oc.get('$Router');

    router
        .add('home', '/', HomeController, HomeView)
        .add(RouteNames.ERROR, '/error', ErrorController, ErrorView)
        .add(RouteNames.NOT_FOUND, '/not-found', NotFoundController, NotFoundView);
}
```

### 1. Route name

First argument passed to the `add()` method is **unique route name**. This name is then used when [creating a link](#linking-to-routes).

### 2. Route path and parameters

Second argument is a path to be matched. Inside the URL you can use parameter substituions. Parameter name can contain only letters `a-zA-Z`, numbers `0-9`, underscores `_` and hyphens `-` and is preceeded by colon `:`.

```javascript
router.add('order-detail', '/user/:userId/orders/:orderId', OrderController, OrderView);
```

The `userId` and `orderId` parameters are then accessible in `OrderController` via `this.params`.

```javascript
// app/page/order/OrderController.js
import AbstractController from 'ima/controller/AbstractController';

class OrderController extends AbstractController {

    // ... Probably construct() with userService and orderSerivce dependencies

    load() {
        let userPromise = this._userService.getUser(this.params.userId);
        let orderPromise = this._orderService.getOrder(this.params.orderId);

        return {
            user: userPromise,
            order: orderPromise
        }
    }
}
```

Parameters can also be marked as optional by placing question mark `?` after the colon `:`.
> **Note:** Optional parameters can be placed only after the last slash. Doing otherwise can cause unexpected behavior.

```javascript
router.add('user-detail', '/profile/:?userId', UserController, UserView);
```

### 3. Controller and View

Next 2 parameters are controller and view class. When a route is matched the assigned controller goes through its full [lifecycle](Controller-lifecycle) and renders the [view](Views).

### 4. Options

The last parameter are options for the route.

@todo

```javascript
{
    onlyUpdate: false,
    autoScroll: true,
    allowSPA: true,
    documentView: null,
    managedRootView: null
}
```

## Linking to routes

Creating links is done via the `link()` method on Router. Inside the **Views** and **Components** you can use helper function `this.link()` inherited from `ima/page/AbstractComponent` or `ima/page/AbstractPureComponent`. 

> **Note:** Under the hood, `this.link()` is only alias for `this.utils.$Router.link()`.

```jsx
render() {
    const orderLink = this.link('order-detail', {
        userId: this.props.user.id,
        orderId: this.props.order.id
    });
    return <a href={orderLink}>View order</a>
}
```

Linking in **Controllers** requires a few more steps but still is manageble. First you import **Router** via dependencies. 

> **Note:** For more info about Dependency Injection see [Object Container](Object-Container).

```javascript
import AbstractController from 'ima/controller/AbstractController';

export default class DetailController extends AbstractController {

    static get $dependencies() {
        return [
            '$Router'
        ];
    }

    constructor(router) {
        this._router = router;
    }
```

Then you're free to use `this._router.link()` method as you wish.




