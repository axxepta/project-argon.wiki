BaseX itself has no concept for permanent file locking and file versions.
The Argon plugin stores meta information about files in _hidden_ databases (database names starting with ~).
These databases are not listed in the overview of the Argon plugin.

## File Locking
All files that are opened write-enabled (checked out) in Oxygen are registered in a file `~usermanagement` in a database `~argon`.
File lock entries are stored in a `locks` element in this file.
In the class `*customprotocol.CustomProtocolURLHandlerExtension`, there are defined three different protocols for the Argon plugin, for access of databases (`argon://`), and the special file system folders _repo_ (`argonrepo://`) and _restxq_ (`argonrestxq://`).  
In accordance with the these protocols, files checked out from these sources are listed as elements of type
`database`, `restxq`, or `repo` in the `locks` element, with the attribute `user` specifying which user checked out the file, and the text content of the element indicating the resource name under the specific source. Content of an exemplary  `~usermanagement` file:

`<usermanagement>`  
`  <locks>`  
`    <database user="test2">test1/file02.xml</database>`  
`    <restxq user="admin">testquery.xq</restxq>`  
`    <repo user="admin">test2.txt</repo>`  
`  </locks>`  
`</usermanagement>`  

For _Check Out_, files have to be registered before they are opened, files checked out already by another user cannot be opened write-enabled.

## Version control
To be described soon...