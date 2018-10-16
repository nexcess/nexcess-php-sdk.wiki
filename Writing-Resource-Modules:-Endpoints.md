# Endpoints

Endpoints represent an API endpoint and the action(s) that can be performed on it.
Endpoints must have a method for every action that can be performed on the endpoint.

Endpoints must:
- be named `Nexcess\Sdk\Resource\<MODULE_NAME>\Endpoint`
- implement `Nexcess\Sdk\Resource\Readable`
- extend from `Nexcess\Sdk\Resource\Endpoint`
- extend from `Nexcess\Sdk\Resource\ServiceEndpoint`, if its entity is a service
- implement `Nexcess\Sdk\Resource\Creatable`, if it can create new entities
- implement `Nexcess\Sdk\Resource\Updatable`, if it can update entity properties
- implement `Nexcess\Sdk\Resource\Deletable`, if it can delete entities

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
  Resource\ApiToken\Entity,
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
  protected const _MODEL_FQCN = Entity::class;
}
```
Note that an Endpoint needs to define the URI it accesses (`api-token`, in this case) and the fully qualified classname of its associated Entity class.
Where there are no special processes required for creating/updating/deleting an Entity, the Endpoint can simply implement the appropriate interface and `use` the appropriate traits.

Writing Actions for an Endpoint is not too complicated.
All actions will basically follow the same format:
```php
  /**
   * Switches PHP versions active on an existing cloud account.
   *
   * @param Entity $entity Cloud server instance
   * @param string $version Desired PHP version
   * @return Endpoint $this
   * @throws ApiException If request fails
   */
  public function setPhpVersion(
    Entity $entity,
    string $version
  ) : Endpoint {
    $this->_client->request(
      'POST',
      self::_URI . "/{$entity->getId()}",
      ['json' => ['_action' => 'set-php-version', 'php_version' => $version]]
    );

    $this->_wait($this->_waitUntilPhpVersion($entity, $version));

    return $this;
  }

  /**
   * Builds callback to wait() for a cloud account to update php versions.
   *
   * @param Entity $entity The CloudAccount instance to check
   * @param string $version The target php version
   * @return Closure Callback for wait()
   */
  protected function _waitUntilPhpVersion(
    Entity $entity,
    string $version
  ) : Closure {
    return function (Endpoint $endpoint) use ($entity, $version) {
      $entity->sync($this->_retrieve($entity->getId()));
      return $entity->get('php_version') === $version;
    };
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
  The `_wait()` method allows for this by setting a callback that polls the API and syncs the Entity when it sees everything is ready.

  If the user chooses to `wait()`, the callback will be invoked periodically until it returns `true`.
  It will receive the Endpoint as its argument, and can be implemented as a Closure to provide access to the Entity (or other relevant variables).

  NOTE, the callback may not be invoked at all, if the user doesn't choose to `wait()`.
  Be sure everything still works correctly (less syncing results to the Entity) if the user chooses to "fire and forget."

- if there is no other return value, return `$this` for fluent method chaining.

Actions must also include a parameter summary in `getParams()`. By default, this method builds summaries from items in the Endpoint's `_PARAMS` array. 
```php
  protected const _PARAMS = [
    'setPhpVersion' => ['version' => [Util::TYPE_STRING]]
  ];
```
Parameters are listed in an array, indexed by method name. The first item is required and defines the parameter's type using one of the `Util::TYPE_*` constants.  The second item is optional and indicates whether the parameter is required (defaults to `true`). A language file entry, indexed under `resource.{module name}.{method name}.{parameter name}`, is used for the parameter description:
```json
{
  "resource": {
    "CloudAccount": {
      "setPhpVersion": {
        "version": "Target PHP version to use on cloud account. @see CloudAccount::getAvailablePhpVersions()."
```
If an action has no parameters, set an empty array.

The parameter summary can also be used to perform basic input validation:
```php
  $this->_validateParams($method_name, $inputs);
```
`_validateParams` throws if a required input is missing, or if an input is of the wrong type. Note that more fine-grained validation should be deferred to the API; it should not be reproduced by the SDK.