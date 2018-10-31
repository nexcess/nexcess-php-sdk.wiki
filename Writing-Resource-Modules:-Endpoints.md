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
Most actions will follow the same basic format:
```php
  /**
   * Starts an existing cloud server.
   *
   * @param Entity $entity Cloud Server model
   * @return Endpoint $this
   * @throws ApiException If request fails
   */
  public function start(Entity $entity) : PromisedResource {
    $this->_post(
      self::_URI . "/{$entity->getId()}",
      ['json' => ['_action' => 'start']]
    );
    return $this->_buildPromise($entity)
      ->waitUntil($this->_waitForStart());
  }
```
There are two steps:
- make request to Api.
  This is very similar to how Guzzle works: pass the URI path and any request parameters.
  The Sdk Client will resolve the full URL and add any required headers.
  Parameters should (almost) always be provided under the `'json'` key.
  
- return a Promise.
  Because some actions are queued or do not complete immediately, the user may need to wait for the action to complete before proceeding.
  Returning a Promise allows the user to be sure their code is not invoked until the action completes.
  
  When the action is already complete at the time the api response is sent, the Promise can be returned directly.
  
  If the action is/may not be complete, the Sdk needs to provide a poller callback that checks on the action's status.
  The Promise will invoke this function periodically, providing the promised `$entity` as its argument, until it returns `true`.
  
```php
  /**
   * Builds callback to wait() for a cloud server to turn on.
   *
   * @return Closure Callback for wait()
   */
  protected function _waitForStart() : Closure {
    return function ($entity) {
      $this->sync($entity);
      return $entity->get('power_status') === 'on';
    };
  }
```
In most cases, the poller method will only do two things:
- sync the `$entity`'s current state with the Api
- check some property to determine whether the action has completed

Returning `true` means the action has completed and polling should stop.
Returning `false` means the action has not completed and polling should continue.
Throwing an Exception will cause polling to fail.
The Promise handles looping, intervals, timeouts, exception handling, and so forth; these should not be handled in the poller callback.

This polling is done before, and is independent of, any `then()` handlers added by the user. 
Note that polling _may_ never occur at all — it will only be performed it the user decides it is necessary, and calls `wait()` on the Promise.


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