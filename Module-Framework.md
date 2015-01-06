The module framework is fairly barebones. It can hold modules, and alow modules to find out about other modules, and bugger all else.

There are a number of features the framework desperately need, in particular:
* A system by which modules can broadcast a message for other modules to catch, as well as send directed messages to a named module
* Allow modules to be loaded and unloaded dynamically
* An attempt to prevent or at least restrict modules from interacting dircetly, wherever possible.

In theory all modules should be totally isolated from eachother, simply sending and receiving messages, as well as interacting with the Reddit API, and various files.