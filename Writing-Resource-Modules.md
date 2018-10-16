# Overview

The SDK is divided into modules for each resource accessible from the API. Each module contains an Endpoint and an Entity.

The Endpoint is the "controller" and contains all the logic of actually using the API, including methods for each Action.
```php
$endpoint = $client->getEndpoint('SomeResource');
$endpoint = $client->getEndpoint(SomeResource::class);
$endpoint = $client->SomeResource;
```

The Entity is the resource itself, and holds the resource state (data).
```php
// new entity
$entity = $endpoint->getModel();
$entity = $client->getModel('SomeResource');
$entity = $client->getModel(SomeResource::class);

// existing entity
$id = 5;
$entity = $endpoint->retrieve($id);
$entity = $client->SomeResource($id);
```
For convenience, Endpoint methods (api actions) are proxied on the Entity.
The only difference is that, when you call the method on the Entity object, it also calls `wait()` and does not return until it has sync'd with the new state.
To summarize:
```php
// this
$entity->someAction($arg);

// performs the same actions as this
$endpoint->someAction($entity, $arg)->wait();
```
Endpoints and Entities both use _fluent interfaces_: when a method would otherwise return void, it should return the instance (`$this`) for method chaining instead.

Modules may have other classes when needed, for example, a module might have a dedicated `Exception` or `Collection` class.

Read more about:
- [Writing Endpoints](https://github.com/nexcess/nexcess-php-sdk/wiki/Writing-Resource-Modules:-Endpoints)
- [Writing Entities](https://github.com/nexcess/nexcess-php-sdk/wiki/Writing-Resource-Modules:-Resources-(Entities))