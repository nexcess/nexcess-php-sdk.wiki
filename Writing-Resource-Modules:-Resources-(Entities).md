# Entities

Entities are mainly getters and setters, with additional methods that proxy the methods of their associated Endpoint.
It's important to note that Entities _might not_ have a reference to their Endpoint, depending on how they were created.
In such cases, they behave like a plain Value object, and trying to use their proxy methods will throw an exception.

Entities must:
- be named `Nexcess\Sdk\Resource\<MODULE_NAME>\Entity`
- implement `Nexcess\Sdk\Resource\Modelable`
- extend from `Nexcess\Sdk\Resource\Model`
- extend from `Nexcess\Sdk\Resource\Service\Entity`, if it represents a service resource

Basic getter/setter capability is already built into Entities.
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
class Entitiy extends Model {

  /** {@inheritDoc} */
  protected const _PROPERTY_ALIASES = ['id' => 'token_id'];

  /** {@inheritDoc} */
  protected const _PROPERTY_NAMES = ['token_id', 'name'];

  /** {@inheritDoc} */
  protected const _READONLY_NAMES = ['token', 'identity'];
}
```
- `_PROPERTY_ALIASES` is an alias: property map.
  **All** Entities must alias their id as `id`.
  Other aliases may be made for convenience.
- `_PROPERTY_NAMES` is a list of properties that are readable and writable.
  This includes the "id" and any properties which can be updated directly.
- `_READONLY_NAMES` is a list of properties that are readable, but not writable (i.e., the API cannot edit them directly).

Aliases and readonly names may use dot.notation to allow access to properties on child models.
These property names are used by `get()` and `set()` (and by ArrayAccess) to expose Entity data.
Note that any data returned by the API, but not listed here, will be discarded.

In addition to this get/set capability for literal properties,
Entities can define `get{anything}` and `set{anything}` methods for more complex capabilities.
These custom methods will also be invoked by the normal `get()`/`set()`/ArrayAccess process.
The implementation of these custom getters/setters is dictated by the needs of the Entity, but they should eventually get/set a regular property.
These methods may read from the API when necessary, but **must not** create, update, delete, or perform any other API actions whatsoever.

For convenience, Entities should define methods that proxy each of the methods on the associated Endpoint.
Use the `_getEndpoint()` method to call them, passing the Entity instance along with any args.
The `wait()` method must always be called by these proxy methods, as the Endpoint is not exposed and the user would otherwise have no opportunity to invoke it.
The method, if not returning another value, must return `$this` for fluent method chaining.
```php
  /**
   * Switches PHP version on this cloud account.
   *
   * @param string $version Target PHP version
   * @return Entity $this
   * @throws ResourceException If endpoint not available
   * @throws ApiException If request fails
   */
  public function setPhpVersion(string $version) : Entity {
    $this->_getEndpoint()->setPhpVersion($this, $version)->wait();

    return $this;
  }
```