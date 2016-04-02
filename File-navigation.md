This page describes the router settings for the navigation file.  
For a file or folder list directives structure describes at [List view / Grid view and infinite scroll](List-view---Grid-view-and-infinite-scroll).  

First of all, start `/drive` path to the top and there is a sub path specified in accordance with the format of Google Drive.  
* mydrive
* incoming
* recent
* starred
* trash

And these three are all points to the root folder.
* `/drive`
* `/drive/mydrive`
* `/drive/folder/{id of root folder}`

Using id property of metadata of folder obtained through the [get](https://developers.google.com/drive/v2/reference/files/get#http-request), [list](https://developers.google.com/drive/v2/reference/files/list) APIs to specify a folder to view a `/drive/folder/{id of folder}` format.
