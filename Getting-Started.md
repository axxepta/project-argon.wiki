## What it is
Argon is a plugin for the XML Editor [Oxygen XML] (https://www.oxygenxml.com/)
by [SyncRO Soft SLR] (http://www.sync.ro/).  

It integrates access to the open source XML database [BaseX] (http://basex.org/) into Oxygen Author and Oxygen Editor. You can easily browse through the databases, open resources from and insert into them.  
File locking ensures consistent states of the files opened by multiple users.  
Additionally, you can switch on a simple version control feature and reply to your co-workers comments.

The Oxygen team provides lots of valuable [help] (https://www.oxygenxml.com/oxygen_sdk.html) on programming extensions for the editor and also a 
[Javadoc] (https://www.oxygenxml.com/InstData/Editor/SDK/javadoc/index.html?ro/sync/exml/plugin/Plugin.html)
of the API.  
On these pages you will find a description for several pre-defined plugin types. Argon mainly implements the following types of plugins:
* Workspace Access Plugin Extension (integration of database tree and actions)
* Custom Protocol Plugin Extension (communication interface for data exchange with BaseX server)
* Lock Handler Plugin Extension (file locking for files opened in the editor)

## What you need
You should download the [Oxygen SDK] (https://www.oxygenxml.com/oxygen_sdk.html) from the editor's web page (free registration needed).
One of the latest SDK jars is also included in this repository's libs folder. But the SDK package contains also valuable example projects.

For testing purposes a local instance of the BaseX server is recommended. You can download the current version [here] (http://basex.org/products/download/all-downloads/), install or unzip the package, and start the server with _basexhttp_ in the console. The preset connection settings in the Argon project are matched to the settings an unmodified local server will start with.

We use _IntelliJ IDEA_ as IDE and _Gradle_ as build tool. If you want to use _Eclipse_ and/or _maven_ instead, you will have some adjustments to make in the project files which will not be described here.

Download a copy of this repository.

And of course you will need an Oxygen Author or Oxygen Editor itself.

## Setting up the plugin
Oxygen has a built-in extension manager. If you managed to compile and jar the project's classes you have to bundle them with the `plugin.xml` file and can adjust the `extension.xml` in the main directory to the location of your bundle as described on the Oxygen SDK pages (essentially, you have to change the `xt:location` element in the XML file).  
But Oxygen expects a new version number in the `extension.xml` every time you perform an update (compiled your project and want to test the new build).

A far more convenient way for working on the plugin's code is to set links to the built and necessary libs.  
Create a subfolder in _[Oxygen_INSTALL_DIR]\plugins_ for your plugin.
There, create [symbolic links] (https://en.wikipedia.org/wiki/Symbolic_link) to the `plugin.xml`, the `libs` folder in `build`, and the `resources` folder of the project.  
In this way, Oxygen will always load the latest build.
* file link `plugin.xml -> [project_DIR]\plugin.xml`
* directory link `libs -> [project_DIR]\build\libs`
* directory link `resources -> [project_DIR]\build\resources\main`

## Find your way through the code
The file `plugin.xml` registers the plugin components contained in the plugin package to Oxygen.  
The main access point for Oxygen while loading the plugin is the otherwise empty singleton class
`*.workspace.WorkspaceAccessPlugin`.  
The class `*.workspace.ArgonWorkspaceAccessPluginExtension` loads a tree view showing the BaseX server's content, a view for the version control, and adds some menu and toolbar entries.

Currently, all communication with the database server is performed in the class `*.api.RestConnection`, implementing the `*.api.Connection` interface.
All communication takes place as [XQueries] (https://www.w3.org/standards/techs/xquery#w3c_all) sent via REST protocol.
But you can also communicate with BaseX using [other ways] (http://docs.basex.org/wiki/Clients), with witch we fiddled around a little bit before.  
For file transfer operations, the class `*.customprotocol.BaseXByteArrayOutputStream` is an abstraction level higher than the `Connection`.
And as indicated above, the plugin type class `*.customprotocol.CustomProtocolURLHandlerExtension` abstracts this for open and save operations activated by Oxygen.

## What's going on on the other side?
The other side, that's the BaseX server you are connecting with.
