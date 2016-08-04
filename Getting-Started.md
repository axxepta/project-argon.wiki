## What it is
Argon is a plugin for the XML Editor [Oxygen XML] (https://www.oxygenxml.com/)
by [SyncRO Soft SLR] (http://www.sync.ro/).  

It integrates access to the open source XML database [BaseX] (http://basex.org/) into Oxygen Author and Oxygen Editor.

The Oxygen team provides lots of valuable [help] (https://www.oxygenxml.com/oxygen_sdk.html) on programming extensions for the editor and also a Javadoc of the API.  
On these pages you will find a description for several pre-defined plugin types. Argon mainly implements the following types of plugins:
* Workspace Access Plugin Extension
* Custom Protocol Plugin Extension
* Lock Handler Plugin Extension

## What you need
You should download the [Oxygen SDK] (https://www.oxygenxml.com/oxygen_sdk.html) from the editor's web page (free registration needed).
One of the latest SDK jars is also included in this repository's libs folder. But the SDK package contains also valuable example projects.

For testing purposes a local instance of the BaseX server is recommended. You can download the current version [here] (http://basex.org/products/download/all-downloads/), install or unzip the package, and start the server with _basexhttp_ in the console. The preset connection settings in the Argon project are matched to the settings an unmodified local server will start with.

We use _IntelliJ IDEA_ as IDE and _Gradle_ as build tool. If you want to use _Eclipse_ and/or _maven_ instead you have some adjustments to make in the project files which will not be described here.

Download a copy of this repository.

And of course you will need an Oxygen Author or Oxygen Editor itself.

## Setting up the plugin
Oxygen has a built-in extension manager. If you managed to compile and jar the project's classes you have to bundle them with the `plugin.xml` file and can adjust the `extension.xml` in the main directory to the location of your bundle as described on the Oxygen SDK pages (essentially, you have to change the `xt:location` element in the XML file).  
But Oxygen expects a new version number in the `extension.xml` every time you perform an update.

A far more convenient way for working on the plugin's code is to set links to the built and necessary libs.  
Create a subfolder in _[Oxygen_INSTALL_DIR]\plugins_ for your plugin.
Create [symbolic links] (https://en.wikipedia.org/wiki/Symbolic_link) to the `plugin.xml`, the `libs` folder in `build`, and the `resources` folder of the project and give the links the same names as the targets.