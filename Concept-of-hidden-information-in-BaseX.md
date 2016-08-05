BaseX itself has no concept for permanent file locking and file versions.
The Argon plugin stores meta information about files in _hidden_ databases (database names starting with ~).

## File Locking
All files that are opened write-enabled (checked out) in Oxygen are registered in a file `~usermanagement` in a database `~argon`.
File lock entries are stored in a `locks` element.
In the class `*customprotocol.CustomProtocolURLHandlerExtension`, there are defined three different protocols for the Argon plugin, for access of databases (`argon://`), and the special file system folders repo (`argonrepo://`) and restxq (`argonrestxq://`)
In accordance with the these protocols, files checked out from these sources are listed as elements of type
`database`, `restxq`, or `repo` in the `locks` element, with the attribute `user` specifying which user checked out the file, and the text content indicating the resource name under the specific source.

## Version control
To be described soon...