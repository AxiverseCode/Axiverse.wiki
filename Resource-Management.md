The resource system within the engine had two chief components. The virtual file system gives us access to read streams of binary information for different sources. The resource cache, in conjunction with the loaders that are registered to it, takes a URI of a resource and creates an in memory representation of it. In the case of graphics resources, hardware representations will be made and queued to upload to the GPU. These resources can choose keep or dispose their RAM representations depending if the engine will need to use it. It will store the URI of the resource and can choose to load it from the binary stream again if necessary.

## Virtual File System
The resources within the engine are all loaded from a central [virtual file system (VFS)](https://en.wikipedia.org/wiki/Virtual_file_system). This allows data to be loaded different sources or a common source in a uniform manner. This also allows us to develop the game using resources in the local file system while running a deployed game reading resources from a package or archive file. In addition, different data source can be mounted on different subdirectories within the VFS.

## Resource Cache
The resource cache takes the binary data from the virtual file system and loads them into different resource types. We have a resource cache for every specific type (geometry, texture, sound, etc.) that we want to load. We can register loaders to the cache and when we load a resource, we go sequentially through the loaders until one of them says they are able to load the resource. If the resource has already been loaded then we return the already loaded resource.

Currently we will require manual management and unloading of resources. In the future, we should look into automatic unloading of resources if it hasn't been used in a certain amount of time.

**Unloadable Resources**
For graphics resources, there are both in memory intermediate representations and hardware representations where we only maintain a pointer to device resources. For many assets the intermediate representations are no longer necessary. For resource management, we can dispose either the ram or gpu representations.