Welcome to the java7-filesystems wiki!

This pages lists the limitations of the API and implementations

## GENERAL LIMITATIONS

### Non hardcoded limitations

* Currently, all filesystems are **read only**.
* FileStores do not support any form of attributes.

### Hardcoded limitations

* No support for setting file attributes.
* No support for any form of `Channel`s.
    * Note that a consequence of it is that at the moment, `Files.createFile()` always fails...
* Filesystems can only have one root, one FileStore.
* No support for `PathMatcher`s (**VIOLATION OF CONTRACT**, I know).
* No support for `WatchService`s.


## FTP

TODO

## DropBox

TODO

## Amazon S3

TODO
