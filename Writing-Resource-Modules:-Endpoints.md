# Endpoints

Endpoints represent an API endpoint and the action(s) that can be performed on it.
Endpoints must have a method for every action that can be performed on the endpoint.

Endpoints must:
- be named `Nexcess\Sdk\Resource\<MODULE_NAME>\Endpoint`
- implement `Nexcess\Sdk\Resource\Readable`
- extend from `Nexcess\Sdk\Resource\Endpoint`
- extend from `Nexcess\Sdk\Resource\ServiceEndpoint`, if it accesses a service resource
- implement `Nexcess\Sdk\Resource\Creatable`, if new resources can be created via the Endpoint
- implement `Nexcess\Sdk\Resource\Updatable`, if resource properties can be updated via the Endpoint
- implement `Nexcess\Sdk\Resource\Deletable`, if resources can be deleted via the Endpoint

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