# What is it for ?
The environment library is responsible for the environment given to modules. This library replaces some of SF's "unsafe" functions by safe equivalents, preventing modules from crashing the whole mainframe as well as modules interfering with each-other.

# What does it do ?
First of all, the environment library will create a table in which all of the authorized and replaced libraries will be placed. Amongst the replaced SF libraries are for example wire, hooks, timers, channels, etc...

It will then add all of the user-made libraries into the environment and will give that environment table to the bootstrapper which will apply it to modules.

There are a few aspects to take care of when trying to stop modules from interfering with each others.
## Identifiers
When you create a hook, a timer, a callback or any kind of uniquely identified object, we must make sure that all modules can locally use all names at the same time. In order to do that, all modules are given a custom key based on their file path. This ensures that modules will not be able to interfere with each other.

## Networking
In order to achieve the same behavior as the standard net hook, all modules are being ran on custom hook types. From the developer's point of view, the behavior is exactly the same as net aside from needing to account for an added string giving the module's identifier, slightly reducing the packet's total allowed size.