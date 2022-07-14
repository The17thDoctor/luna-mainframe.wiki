# What are modules ?
Luna's structure is divided into 2 main categories, **Libraries** & **Modules**. The first one adds functions for the second one to use.<br>
Those modules are closed environments in which it is safe to code without risking to crash the entire mainframe*.
While libraries are adding some of the basic functions, modules are the files responsible for all of Luna's interactable content.

ℹ️ **Modules are stored under luna/modules/**<br>
\* Time Quota related crashes cannot be caught that easily and thus are the only remaining source of full mainframe crash

# Environment
While libraries share the standard starfall environment, modules have a custom set environment, deprived from some of Starfall's libraries.
Some other libraries were also modified in order to accommodate to modules like timers, hooks, channels, callbacks.
New libraries can also be found, those are added by the libraries under luna/libraries/.

ℹ️ **Two different modules do not share the same environment. In order to communicate with another module, use the [module network library](https://github.com/The17thDoctor/luna-mainframe/wiki/Module-Communication-Library).**