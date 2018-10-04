# Overview

The SDK is divided into modules for each resource accessible from the API. Each module contains an Endpoint and a Resource.

The Endpoint is the "controller" and contains all the logic of actually using the API, including methods for each Action.

The Resource is the "entity" itself, and holds the resource state (data).

For convenience, Endpoint methods (api actions) are proxied on the Resource.
Each return `$this` — the Resource method will return the Resource instance, and the Endpoint method will return the Endpoint instance — for fluent method chaining.
The only difference is that, when you call the method on the Resource object, it also calls `wait()` and does not return until it has sync'd with the new state.
To summarize:
```php
// this
$resource->someAction($arg);

// performs the same actions as this
$endpoint->someAction($resource, $arg)->wait();
```

Modules may have other classes when needed, for example, a module might have a dedicated `Exception` or `Collection` class.

Read more about:
- [Writing Endpoints](https://github.com/nexcess/nexcess-php-sdk/wiki/Writing-Resource-Modules:-Endpoints)
- [Writing Resources](https://github.com/nexcess/nexcess-php-sdk/wiki/Writing-Resource-Modules:-Resources-(Entities))