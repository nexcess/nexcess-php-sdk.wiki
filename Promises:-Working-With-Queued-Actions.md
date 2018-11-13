One of the less obvious issues when using the SDK is that, when an action is triggered, it might take some time to actually complete. This is because, rather than trying to hold the http connection open while working, some actions are _queued_ on the server. For example, when you create a Backup of your Cloud Account, you'll get a Backup object, but the actual backup (on the server) will be queued and won't be finished (ready to download) immediately.

Promises
========

The SDK uses [Guzzle's Promises/A implementation](https://github.com/guzzle/promises) to set up polling for conditions like this, and to allow the user to give callbacks to run once an action is complete.

Methods which return a Promise are named like `when...()` and resolve with the given Entity once some condition is met.
```php
<?php

use Nexcess\Sdk\Resource\CloudAccount\Endpoint;

$endpoint = $client->getEndpoint(Endpoint::moduleName());

$cloud = $endpoint->retrieve(1234);
$backup = $endpoint->createBackup($cloud);
```
In this code, the process of creating a new backup of Cloud Account #1234 has been started successfully, but the `$backup` is not complete. If it is not important to know when the backup is complete, then nothing more needs to be done.

On the other hand, if it _is_ important (for example, if the backup needs to be downloaded once it is finished), it becomes necessary to wait. Once the Promise is _resolved_ it will provide a Backup entity, which is complete and ready for further actions.
```php
$is_complete = $backup->get('complete'); // false

$endpoint->whenBackupComplete($backup)
  ->then(function ($backup) {
    $is_complete = $backup->get('complete'); // true
    $backup->download('/home/Me/Downloads');
    return $backup;
  })
  ->wait();
```
`whenBackupComplete()` returns a _Promise_, which resolves …when the backup is complete. The two methods of interest on the Promise are `then` and `wait`.

`then()` allows the user to provide callbacks to be invoked when the Promise is resolved or rejected. It accepts two arguments, both of which are optional:
- `$onSuccess` is called when the condition is met, and will receive the promised Entity (the `$backup`, in this example).
- `$onFailure` (which is omitted here) is called if the Promise fails (or if there is another error; e.g., if the network connection is lost), and will receive an Exception object.

Handlers are invoked in the order they are provided, and whatever value is returned from one handler will be provided to the next. The value returned from the final handler is what `wait()` will return.

`wait()` begins waiting for the action to complete. **Note**, if `wait()` is not called, no callbacks will be invoked either; the Promise and `then()` callbacks will simply be discarded.

Also note, Promises are _not_ resolved asynchronously. For developers familiar with Promises in Javascript, this might be non-intuitive.