# Upgrading Horde/Routes

## Framework 6.0 / 6.1 and Routes 3.x

When upgrading from Routes 2.x or Framework 5.x, migration from the legacy PSR-0 routing API to
the modern PSR-4 API is the main effort. The legacy API available through lib/ is deprecated and will be removed by Horde 7.

Both APIs are available in the 3.x package and applications can migrate routes incrementally.

The Horde Base application and apps integrating with it have moved from Horde_Routes_Mapper and its ->connect API to the PSR-4 GroupMapper.

### API overview

There are two route mappers:

| API | Intended use |
| --- | --- |
| `Horde_Routes_Mapper` / `Horde\Routes\Mapper` | Legacy `connect()` definitions and compatibility with Horde 5.x and Routes 2.x applications |
| `Horde\Routes\GroupMapper` | PSR-4 / PER-1 compliant model with fluent route definitions, route groups, middleware and named routes |

`GroupMapper` is not a drop-in replacement for `Mapper`. In particular, it
does not support `connect()` and throws `BadMethodCallException` if that method
is called. New code should use `GroupMapper` and `buildRoute()`.

## Defining routes

### Legacy API

Older applications commonly define routes with `connect()`:

```php
use Horde_Routes_Mapper;

$mapper = new Horde_Routes_Mapper();

$mapper->connect(
    'user_show',
    '/users/:id',
    [
        'controller' => 'UserController',
        'action' => 'show',
    ]
);
```

The legacy API also supports a two-argument form if no explicit route name is provided.

```php
$mapper->connect('/users/:id', [
    'controller' => 'UserController',
    'action' => 'show',
]);
```

### Modern API

Use a named route and the fluent builder:

```php
use Horde\Routes\GroupMapper;

$mapper = new GroupMapper();

$mapper->buildRoute('/users/:id', 'UserShow')
    ->withController('UserController')
    ->withAction('show')
    ->requires('id', '\d+')
    ->add();
```

Horde applications commonly use controller class names and middleware stacks:

```php
$mapper->buildRoute(uri: '/t/task', name: 'TaskForm')
    ->withController(TaskFormController::class)
    ->withMiddleware(DefaultStack::get())
    ->add();
```

The route is registered when `add()` is called.

Call `compile()` before
matching or generating URLs if the mapper is not compiled by your harness.
`match()` and `generate()` compile lazily as needed.
In the Horde Application Framework this is automatically done by the router.

## Route groups

Use `group()` when several routes share a prefix, defaults, host, scheme,
port or middleware stack:

```php
$mapper->group([
    'prefix' => '/api/v1',
    'defaults' => ['format' => 'json'],
    'stack' => DefaultStack::get(),
], function (GroupMapper $mapper): void {
    $mapper->buildRoute('/users/:id', 'ApiUser')
        ->withController(UserController::class)
        ->withAction('show')
        ->requires('id', '\d+')
        ->add();
});
```

In Horde 6 Applications each app is implicitly a top-level group.

Nested group prefixes are concatenated. Inner group values override outer
values for host, scheme, port, and middleware; defaults are merged. A route's
`withMiddleware()` or `noMiddleware()` setting overrides the inherited stack.

## Matching requests

The legacy request adapter uses `Horde_Routes_Matcher`:

```php
$matcher = new Horde_Routes_Matcher($mapper, $request);
$match = $matcher->getMatchDict();

$controller = $match['controller'];
$action = $match['action'];
$id = $match['id'] ?? null;
```

The namespaced equivalent is `Horde\Routes\Matcher`. It accepts a legacy
`Horde_Controller_Request` or a PSR-7 `ServerRequestInterface` and extracts the
path. The mapper provides the resolved request definition and the placeholders' values to the request handler.

For modern `GroupMapper` code, match the path directly:

```php
$match = $mapper->match($request->getUri()->getPath());
if ($match === null) {
    // No route matched.
}
```

When the matched `Route` object is also needed, use `routematch()`:

```php
$result = $mapper->routematch($request->getUri()->getPath());
if ($result !== null) {
    [$match, $route] = $result;
    $routeName = $route->routeName;
}
```

`getMatchDict()` remains the compatibility API for `Matcher` and returns the
associative match dictionary. New dispatch code that needs route metadata
should prefer `routematch()` and the typed `MatchResult` available through the
legacy `Mapper`/`Matcher` integration.

## Generating URLs

Legacy code generates a URL from controller/action parameters:

```php
$path = $mapper->generate([
    'controller' => 'UserController',
    'action' => 'show',
    'id' => 42
]);
```

`GroupMapper` uses an equivalent parameter based generation API:

```php
$path = $mapper->generate([
    'controller' => UserController::class,
    'action' => 'show',
    'id' => 42,
]);
```

Generation uses the primary path linked to a RouteName. A RouteName may have linked secondary paths which match but do not generate. This is used to support migrating from older URL patterns to newer paths.

In Horde H6 applications, application-level services generally wrap route
generation by name. For example `horde/base` uses a `RoutesProvider`:

```php
$path = $routesProvider->generateNamedPath('UserShow', ['id' => 42]);
```

Prefer the application service when one is provided instead of reaching into
the mapper directly.

## Secondary and legacy paths

Use secondary paths when a new route must continue accepting an old URL which it no longer actively advertises.
The primary route is used for URL generation. Secondary routes are only for matching:

```php
$mapper->buildRoute('/tasks/:id', 'Task')
    ->withController(TaskController::class)
    ->withAction('show')
    ->withSecondaryRoute('/task.php/:id')
    ->withSecondaryRoute('/legacy/tasks/:id')
    ->add();
```

This avoids registering duplicate routes that dispatch to the same
controller. `horde/base` and `horde/nag` use this pattern for old "script" and
smartmobile URLs.

## Middleware stacks

The legacy API stores a stack in route options:

```php
$mapper->connect('admin', '/admin', [
    'controller' => 'AdminController',
    'stack' => ['Auth', 'Admin'],
]);
```

The modern API makes the stack explicit:

```php
$mapper->buildRoute('/admin', 'Admin')
    ->withController(AdminController::class)
    ->withMiddleware(['Auth', 'Admin'])
    ->add();
```
Often reused stacks should be provided as static class methods instead of repeating them across many routes.
See also Horde 6's DefaultStack::get() for an example.

Use `setDefaultStack()` for a stack inherited by routes without a group or
route specific stack:

```php
$mapper->setDefaultStack(DefaultStack::get());
```

## Migration checklist

1. Keep the existing `Mapper` and `Matcher` integration while migrating route
   definitions if an incremental migration is needed.
2. Replace each `connect()` call with `buildRoute()`, fluent pattern and
   `add()`.
3. Give routes explicit names and use the application's named route URL service
   where available.
4. Move reused prefixes, defaults and middleware into `group()` definitions.
5. Convert duplicate compatibility routes to `withSecondaryRoute()`.
6. Replace direct `getMatchDict()` use in new code with `GroupMapper::match()`
   or `routematch()` as appropriate.

The legacy mapper remains available for compatibility.
Use `GroupMapper` for Horde 6 Framework native applications.
