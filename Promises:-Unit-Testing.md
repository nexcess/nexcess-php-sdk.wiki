The goal in testing Promise methods is to be sure that the Promise polls correctly: not resolving before the desired condition is met, and not continuing to poll once it is.
- set `Promise::OPT_INTERVAL => 0` so polling doesn't slow tests down.
- prepare at least two "polling" responses for the sandbox:
  - one response where the desired condition is not yet met (e.g., `complete = false`)
  - one where it is (e.g., `complete = true`)
- make sure no model/response properties are `null`, soas not to cause extraneous _tryToHydrate() calls (if you get a `503 Service Unavailable` error from the sandbox, this is likely what's happening)

`wait()` for the Promise to resolve, and then assert that the correct model was returned and that the desired condition is now met.

```php
<?php

$entity = $client->getModel('SomeModule');
$promise = $client
  ->getEndpoint('SomeModule')
  ->whenSomethingHappens($entity, [Promise::OPT_INTERVAL => 0]);
$this->assertInstanceOf(Promise::class, $promise);

$sandbox->makeResponse('GET /something', 200, ['something' => false]);
$sandbox->makeResponse('GET /something', 200, ['something' => true]);

$resolved = $promise->wait();
$this->assertTrue($entity->equals($resolved));
$this->assertTrue($resolved->get('something'));
```