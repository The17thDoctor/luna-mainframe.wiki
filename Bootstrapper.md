# What is Luna's Bootstrapper ?
In order to function, all of Luna's files have to be loaded in a specific order and in a special way.
The bootstrapper is here to make sure all files are loaded the proper way and in the proper order.

# How does it work ?
First of all, the main file (luna.txt) will load the bootstrapper from shared. The bootstrapper will then itself load all libraries and modules found in the shared area. It will also implement functions that Luna's main file will be able to use. The main file then includes all files from local, including files that may overwrite the ones from shared (thus prioritizing the local version over the shared one).

In the main file is then written the loading order of Luna's different libraries. An essential part is to load the essentials library first and the environment library last. At this point, the libraries are not yet loaded, they've just been added to a queue.

Then, the main file will by default load Luna's base modules (the ones that are shipped by default with the mainframe, found under luna/modules/base/). Then if the user added priorities, the bootstrapper will load the modules in top priority first then the rest of the modules in the order pairs() will have chosen.

The main file will then call **bootstrapper.loadAllLibraries()** & **bootstrapper.loadAllModules()** which will load all libraries then all modules.

# I want to edit a library file, how do I proceed ?
If you want to edit or even add a library file, just download / create the file under luna/libraries/. If you added a file instead of edited one, you will need to add bootstrapper.addlibrary("your library name.txt) in the main file for luna to load the library. Place it with the cluster of libraries while making sure to load it after the essentials library and before the environment library.

⚠️ **Downloading one of Luna's default library will mean that you will not receive any update for that library.**

# I want to edit a module file, how do I proceed ?
Similar to how you edit / add a library file, you just need to download or create the file in question. Unlike libraries, module files do not need to have a priority set in order to be loaded. Priorities are used only if you need your file to be loaded before or after another.

⚠️ **Downloading one of Luna's base module will mean that you will not receive any update for that module.**

# Troubleshooting
### My library functions are not available in modules.
This means you most probably forgot to tell the environment library to add your functions to the module environment.
If so then make sure you added libraries.addToEnvironment(libraryName, libraryTable) at the end of your code.

### I do not get Luna's latest update.
Make sure you do not have of Luna's base libraries / modules in your local files. As stated above, local files overwrite shared files.
Make sure to also re-upload Luna's file into the starfall chip. **Reloading the chip from the context menu will not work.**