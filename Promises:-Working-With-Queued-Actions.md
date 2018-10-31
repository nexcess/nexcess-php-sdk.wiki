One of the more complex parts of using the SDK is that, when an action is triggered, it might take some time to actually complete. This is because, rather than trying to hold the http connection open while working, some actions are _queued_ on the server. For example, when you create a Backup of your Cloud Account, you'll get a Backup object, but the actual backup will be queued and won't be finished (ready to download) immediately.

Promises
========

The SDK uses [Guzzle's Promises/A implementation](https://github.com/guzzle/promises) to set up polling for conditions like this, and to allow the user to give callbacks to run once an action is complete.

In the SDK, actions which would return an Entity from the Api instead return a Promise which resolves to that Entity.
```php
<?php

use Nexcess\Sdk\Resource\CloudAccount\Endpoint;

$endpoint = $client->getEndpoint(Endpoint::moduleName());

$cloud = $endpoint->retrieve(1234);
$promisedBackup = $endpoint->createBackup($cloud);
```
In this code, `$promisedBackup` is a _Promise_. The process of creating a new backup of Cloud Account #1234 has been started successfully. If it is not important to know when the backup is complete, then nothing more needs to be done.

On the other hand, if it _is_ important (for example, if the backup needs to be downloaded once it is finished), it becomes necessary to wait. Once the Promise is _resolved_ it will provide a Backup entity, which is complete and ready for further actions.
```php
$promisedBackup
  ->then(function ($finishedBackup) {
    $finishedBackup->download('/home/Me/Downloads');
  })
  ->wait();
```
The two methods of interest on the Promise are `then` and `wait`.

`then()` allows the user to provide callbacks to be invoked when the Promise is resolved or rejected. It accepts two arguments, both of which are optional:
- `$onSuccess` is called when the action is successfully completed, and will receive the promised Entity (the `$finishedBackup`, in this example).
- `$onFailure` (which is omitted here) is called if the action fails (or if there is another error; e.g., if the network connection is lost), and will receive an Exception object.

Handlers are invoked in the order they are provided, and whatever value is returned from one handler will be provided to the next. The value returned from the final handler is what `wait()` will return.

`wait()` begins waiting for the action to complete. Note, if `wait()` is not called, no callbacks will be invoked either; the Promise and `then()` callbacks will simply be discarded.

Also note, Promises are _not_ resolved asynchronously. For developers familiar with Promises in Javascript, this might be non-intuitive.