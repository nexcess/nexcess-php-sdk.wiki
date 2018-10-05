# Overview

The SDK is divided into modules for each resource accessible from the API. Each module contains an Endpoint and a Resource.

The Endpoint is the "controller" and contains all the logic of actually using the API, including methods for each Action.
```php
$endpoint = $client->getEndpoint('SomeResource');
$endpoint = $client->getEndpoint(SomeResource::class);
$endpoint = $client->SomeResource;
```

The Resource is the "entity" itself, and holds the resource state (data).
```php
// new resource
$resource = $endpoint->getModel();
$resource = $client->getModel('SomeResource');
$resource = $client->getModel(SomeResource::class);

// existing resource
$id = 5;
$resource = $endpoint->retrieve($id);
$resource = $client->SomeResource($id);
```

For convenience, Endpoint methods (api actions) are proxied on the Resource.
Endpoints and Resources both use _fluent interfaces_: when a method would otherwise return void, it should return the instance (`$this`) for method chaining instead.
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