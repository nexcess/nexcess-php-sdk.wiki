Endpoints and Entities have "base" tests that their test suites should extend from.
These define some tests that are common to all subclasses.
In many cases, the subclass' test will only need to define a few constant values and a dataprovider.

## Endpoints
EndpointTestCase defines the following tests:

#### testGetModel
Covers Endpoint::getModel().
Tests that an Endpoint can get a new model instance, and associates itself with the model.

Depends on:
- `_SUBJECT_FQCN`. The fully qualified classname of the Endpoint being tested.
- `_SUBJECT_MODEL_FQCN`. The fully qualified classname of the primary model the Endpoint handles
  (e.g., the CloudAccount Endpoint handles several models, but primarily works with the CloudAccount model).

When an Endpoint normally handles more than one model
(e.g., the CloudAccount Endpoint handles both CloudAccount and CloudAccount\Backup models),
this test method should be extended.
Call the parent test, and then implement test logic for using `getModel()` with the additional class(es).

#### testGetParams
Set for removal. New tests should stub this method like:
```php
public function testGetParams(string $action, array $expected) {
  $this->markTestSkipped();
}
```

#### testList
Covers Endpoint::list().
Tests that an Endpoint can correctly retrieve a list of objects from the API (including that the query string is composed correctly), build a Collection of Models from the response, and ensure the Collection is properly filtered.

Depends on:
- `_SUBJECT_FQCN`. The fully qualified classname of the Endpoint being tested.
- `_SUBJECT_MODEL_FQCN`. The fully qualified classname of the primary model the Endpoint handles.
- `_RESOURCE_LISTS`. An array of <response resource>:<filter> pairs.
  The resource file must contain a json response for the filter, as would be returned from `GET /endpoint?<filter pairs>`.
  The filter is a map of property:value pairs (e.g., `['type' => 'virt-guest-cloud', 'status' => 'enabled']`).

#### testRetrieve
Covers Endpoint::retrieve().
Tests that an Endpoint correctly retrieves data from the api and syncs it to a new model.

Depends on:
- `_SUBJECT_FQCN`. The fully qualified classname of the Endpoint being tested.
- `_SUBJECT_MODEL_FQCN`. The fully qualified classname of the primary model the Endpoint handles.
- `_RESOURCE_INSTANCES`. An array of <response resource>:<model data resource> pairs.
  The response resource must contain a json response, as would be returned from `GET /endpoint/<id>`.
  The model data resource must return an array of expected property:value pairs, as would be returned from `$model->toArray(false)`.



## Models
ModelTestCase defines the following tests:

#### testArray
Covers Model::toArray(), Model::toCollapsedArray().
Tests that a Model correctly serializes its data as an array.

Depends on:
- `_SUBJECT_FQCN`. The fully qualified classname of the Model being tested.
- `_RESOURCE_FROMARRAY`. A resource file containing a json response, as would be returned from `GET /endpoint/<id>`.
- `_RESOURCE_TOARRAY`. A resource file which returns an array of expected property:value pairs, as would be returned from `$model->toArray(false)`.
- `_RESOURCE_TOCOLLAPSEDARRAY`. A resource file which returns an array of expected property:value pairs, as would be returned from `$model->toCollapsedArray()`.

#### testEquals
Covers Model::equals().
Tests that a Model correctly compares itself to other models by type and by id.

Depends on:
- `_SUBJECT_FQCN`. The fully qualified classname of the Endpoint being tested.

This test is self-contained, but must be overridden if a model implements its own comparison logic (e.g., as CloudAccount\Backup does).

#### testExists
Covers Model::exists(), Model::offsetExists().
Tests that a model correctly reports on read-only, writable, and non-existant properties.

Depends on:
- `_SUBJECT_FQCN`. The fully qualified classname of the Endpoint being tested.

This test is self-contained, but its dataprovider `existsProvider()` must be overridden if a model has a property named "foo" or "bar".

#### testGetId
Covers Model::getId().
Tests that a Model reports its id correctly.

Depends on:
- `_SUBJECT_FQCN`. The fully qualified classname of the Endpoint being tested.

This test is self-contained, but must be overridden if a model has a nonstandard id (e.g., as CloudAccount\Backup does).

#### testGetSet
Covers Model::get(), Model::offsetGet(), Model::offsetSet(), Model::offsetUnset(), Model::set(), Model::unset().
Tests that a Model correctly sets and gets a property value, including attempts to set nonexistant or readonly properties or other failure cases.

Depends on:
- `_SUBJECT_FQCN`. The fully qualified classname of the Endpoint being tested.
- `_RESOURCE_FROMARRAY`. A resource file containing a json response, as would be returned from `GET /endpoint/<id>`.
- `_RESOURCE_TOARRAY`. A resource file which returns an array of expected property:value pairs, as would be returned from `$model->toArray(false)`.

If a Model has dedicated `get{someProperty}` or `set{someProperty}` methods,
those methods should have their own tests,
but this test may need to be extended or overridden to account for them.

#### testIsReal
Covers Model::isReal().
Tests that a Model correctly checks whether it is stored on the API.

Depends on:
- `_SUBJECT_FQCN`. The fully qualified classname of the Endpoint being tested.

This test is self-contained, but must be overridden if a model implements its own comparison logic (e.g., as CloudAccount\Backup does).

#### testSync
Covers Model::sync().
Tests that a Model correctly parses given data and sets property values.

Depends on:
- `_SUBJECT_FQCN`. The fully qualified classname of the Endpoint being tested.
- `_RESOURCE_FROMARRAY`. A resource file containing a json response, as would be returned from `GET /endpoint/<id>`.
- `_RESOURCE_TOARRAY`. A resource file which returns an array of expected property:value pairs, as would be returned from `$model->toArray(false)`.

This test is self-contained, but its dataProvider `syncProvider()` may need to be extended with additional testcases if a Model implements any special logic in sync().