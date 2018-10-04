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

# Endpoints

Endpoints represent an API endpoint and the action(s) that can be performed on it.
Endpoints must have a method for every action that can be performed on the endpoint.

Endpoints must:
- be named `Nexcess\Sdk\Resource\<MODULE_NAME>\Endpoint`
- implement `Nexcess\Sdk\Resource\Readable`
- extend from `Nexcess\Sdk\Resource\Endpoint`
- extend from `Nexcess\Sdk\Resource\ServiceEndpoint`, if it accesses a service resource
- use `Nexcess\Sdk\Resource\Creatable`, if new resources can be created via the Endpoint
- use `Nexcess\Sdk\Resource\Updatable`, if resource properties can be updated via the Endpoint
- use `Nexcess\Sdk\Resource\Deletable`, if resources can be deleted via the Endpoint

Endpoint classes might be very simple, depending on what functionality they expose.
For example, Api Tokens only need to be created, updated, or deleted; there's no other actions to perform on them:
```php
<?php
/**
 * @package Nexcess-SDK
 * @license https://opensource.org/licenses/MIT
 * @copyright 2018 Nexcess.net, LLC
 */

declare(strict_types  = 1);

namespace Nexcess\Sdk\Resource\ApiToken;

use Nexcess\Sdk\ {
  Resource\ApiToken\Resource,
  Resource\Create,
  Resource\Createable,
  Resource\Delete,
  Resource\Deleteable,
  Resource\Endpoint as BaseEndpoint,
  Resource\Update,
  Resource\Updateable
};

/**
 * API actions for portal Login.
 */
class Endpoint
  extends BaseEndpoint
  implements Creatable, Deletable, Updatable {
  use Create, Delete, Update;

  /** {@inheritDoc} */
  protected const _URI = 'api-token';

  /** {@inheritDoc} */
  protected const _MODEL_FQCN = Resource::class;
}
```
Note that an Endpoint needs to define the URI it accesses (`api-token`, in this case) and the fully qualified classname of its associated Resource class.
Where there are no special processes required for creating/updating/deleting a resource, the Endpoint can simply implement the appropriate interface and `use` the appropriate traits.

Writing Actions for an Endpoint is not too complicated.
All actions will basically follow the same format:
```php
/**
 * Switches PHP versions active on an existing cloud account.
 *
 * @param Resource $resource Cloud server instance
 * @param string $version Desired PHP version
 * @return Endpoint $this
 * @throws ApiException If request fails
 */
public function setPhpVersion(Resource $resource, string $version) : Endpoint {
  $this->_client->request(
    'POST',
    self::_URI . "/{$resource->getId()}",
    ['json' => ['_action' => 'set-php-version', 'php_version' => $version]]
  );

  $this->_wait(function ($endpoint) use ($resource, $version) {
    $updated = $endpoint->retrieve($resource->getId());
    if ($updated->get('php_version') === $version) {
      $resource->sync(['environment' => $updated->get('environment')]);
      return true;
    }
  });

  return $this;
}
```
There are three steps:
- make request to API.
  This is very similar to how Guzzle works: pass the HTTP method, the URI path, and any request parameters.
  The Sdk Client will resolve the full URL and add any required headers.
  Parameters should (almost) always be provided under the `'json'` key.

  Remember that because the SDK is a library, not an application, input validation should be deferred to NocWorx.
  If request data is invalid, NocWorx will return a 422 response, which will cause an Exception to be thrown and the user can handle the situation as desired.

- sync response from API
  Since many actions that the API will perform are queued (asynchronous), the user may need to wait for the to complete before proceeding.
  The `_wait()` method allows for this by setting a callback that polls the API and syncs the Resource when it sees everything is ready.

  If the user chooses to `wait()`, the callback will be invoked periodically until it returns `true`.
  It will receive the Endpoint as its argument, and can be implemented as a Closure to provide access to the Resource (or other relevant variables).

  NOTE, the callback may not be invoked at all, if the user doesn't choose to `wait()`.
  Be sure everything still works correctly (less syncing results to the Resource) if the user chooses to "fire and forget."

- return `$this` for fluent method chaining.


# Resources

Resources are mainly getters and setters, with additional methods that proxy the methods of their associated Endpoint.
It's important to note that Resources _might not_ have a reference to their Endpoint, depending on how they were created.
In such cases, they behave like a plain Value object.

Resources must:
- be named `Nexcess\Sdk\Resource\<MODULE_NAME>\Resource`
- implement `Nexcess\Sdk\Resource\Modelable`
- extend from `Nexcess\Sdk\Resource\Model`
- extend from `Nexcess\Sdk\Resource\Service`, if it represents a service resource

Basic getter/setter capability is already built into Resources.
In the simple case, you'll only need to define a few consts so the class knows which properties exist and how to access them:
```php
<?php
/**
 * @package Nexcess-SDK
 * @license https://opensource.org/licenses/MIT
 * @copyright 2018 Nexcess.net, LLC
 */

declare(strict_types  = 1);

namespace Nexcess\Sdk\Resource\ApiToken;

use Nexcess\Sdk\Resource\Model;

/**
 * API Token.
 */
class Resource extends Model {

  /** {@inheritDoc} */
  protected const _PROPERTY_ALIASES = ['id' => 'token_id'];

  /** {@inheritDoc} */
  protected const _PROPERTY_NAMES = ['token_id', 'name'];

  /** {@inheritDoc} */
  protected const _READONLY_NAMES = ['token', 'identity'];
}
```
- `_PROPERTY_ALIASES` is an alias: property map.
  **All** Resources must alias their id as `id`.
  Other aliases may be made for convenience.
- `_PROPERTY_NAMES` is a list of properties that are readable and writable.
  This includes the "id" and any properties which can be updated directly.
- `_READONLY_NAMES` is a list of properties that are readable, but not writable (i.e., the API cannot edit them directly).

Aliases and readonly names may use dot.notation to allow access to properties on child models.
These property names are used by `get()` and `set()` (and by ArrayAccess) to expose Resource data.
Note that any data returned by the API, but not listed here, will be discarded.

In addition to this get/set capability for literal properties,
Resources can define `get{anything}` and `set{anything}` methods for more complex capabilities.
These custom methods will also be invoked by the normal `get()`/`set()`/ArrayAccess process.
The implementation of these custom getters/setters is dictated by the needs of the Resource, but they should eventually get/set a regular property.
These methods may read from the API when necessary, but **must not** create, update, delete, or perform any actions whatsoever.

For convenience, Resources should define methods that proxy each of the methods on the associated Endpoint.
Use the `_getEndpoint()` method to call them, passing the Resource instance along with any args.
The `wait()` method must always be called by these proxy methods, as the Endpoint is not exposed and the user would otherwise have no opportunity to invoke it.
The method must return `$this` for fluent method chaining.
```php
  /**
   * Switches PHP version on this cloud account.
   *
   * @param string $version Target PHP version
   * @return Resource $this
   * @throws ResourceException If endpoint not available
   * @throws ApiException If request fails
   */
  public function setPhpVersion(string $version) : Resource {
    $this->_getEndpoint()->setPhpVersion($this, $version)->wait();

    return $this;
  }
```