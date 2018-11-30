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
Covers Endpoint::getParams().
Tests that an Endpoint can provide correct validation information and descriptions for parameters required by each of its actions.

Depends on:
- `_SUBJECT_FQCN`. The fully qualified classname of the Endpoint being tested.
- `getParamsProvider()`. Each testcase returned must include:
  - string `$0` The "action" to test getting params for.
    This is the same as the `__FUNCTION__` name (e.g., "create").
  - array `$1` Parameter name:details map. Details are:
    - string `$0` Value type; one of the Util::TYPE_** constants
    - bool `$1` True if required; false if optional
    - string `$2` Parameter description

#### testList
Covers Endpoint::list().
Tests that an Endpoint can correctly retrieve and filter lists of objects.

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