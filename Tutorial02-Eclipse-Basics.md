# Eclipse basics

* [Overall Plan](#overall-plan)
* [Eclipse installation](#eclipse-installation)
* [Basic concepts of Eclipse Workbench](#basic-concepts-of-eclipse-workbench)
  * [Basic terminology of Eclipse workbench](#basic-terminology-of-eclipse-workbench)
  * [Eclipse Plug-in](#eclipse-plug-in)
* [Plug-in project from existing JAR: cz.cuni.mff.d3s.nprg044.twitter.api](#plug-in-project-from-existing-jar-czcunimffd3snprg044twitterapi)
* [Simple plug-in project: cz.cuni.mff.d3s.nprg044.twitter.api.test](#simple-plug-in-project-czcunimffd3snprg044twitterapitest)
  * [Run the plug-in](#run-the-plug-in)
  * [Debugging](#debugging)
* [Commands](#commands)
* [Plug-in defining commands: cz.cuni.mff.d3s.nprg044.twitter.commands](#plug-in-defining-commands-czcunimffd3snprg044twittercommands)
  * [Your tasks (exercise)](#your-tasks-exercise)
* [Useful Hints](#useful-hints)
* [Recommended reading & links](#recommended-reading--links)
 

## Overall Plan

The overall plan of the lectures about Eclipse is to show basics of the Eclipse RCP development on a simple example of [[Twitter client|Example Twitter Client Design]]. 
The tutorial and source code are published at https://github.com/d3slect/nprg044-eclipse-platform/. 

This text serves as an outline for the lectures.
 
## Eclipse installation

Go to http://www.eclipse.org/downloads/ and download *Eclipse for RCP and RAP developers*. 
Unpack the downloaded archive and run the command `eclipse`.

<!--
In running eclipse select _Help_ - _Install New Software_. Into _Work with_ add location
`http://download.eclipse.org/e4/downloads/drops/S-0.17-201501051100/repository/`, hit enter and from the list select _Eclipse 4 - Core Tools_. Select _Next_ and confirm the installation.
If _Install Remediation Page_ appears leave the option _Keep my installation the same and modify the items being installed..._ selected and hit _Finish_.
-->

## Basic concepts of Eclipse Workbench

### Eclipse platform design

Eclipse IDE is a Java application running on top of the extended OSGi Equinox runtime. It is composed of OSGi bundles called Eclipse plugins.
[[images/eclipse4-architecture.png]]
_Image taken from [[http://www.vogella.com/tutorials/EclipseRCP/article.html#architecture]]_

  - *Platform runtime* - Defines the extension points and plug-in model. It dynamically discovers plug-ins and maintains information about the plug-ins and their extension points in a platform registry. Plug-ins are started when required according to the user operation of the platform. The runtime is implemented using the OSGi framework. The runtime kernel is constituted by the plugins `org.eclipse.core.runtime` and `org.eclipse.osgi`.
    - *Plugin* - an extended OSGi bundle. Defines `MANIFEST.MF` (bundle metadata) and `plugin.xml` (plugin metadata).
  - *Workbench* - View of the platform. Responsible for displaying GUI components.
  - Eclipse 3.x API is reimplemented using 4.x API to be able to run 3.x plugins on the new platform without modifications.

### Eclipse installation

Important files and directories
```
eclipse/
 |-configuration/
  - config.ini
 |-features/
 |-plugins/
 - artifacts.xml
 - eclipse
 - eclipse.ini
```

### Eclipse launcher

Eclipse can be started using a binary launcher which detects the available Java platform and launches the Eclipse Java application:
Parameters of the Eclipse Java application are stored in the file `eclipse.ini`.
```
-startup
plugins/org.eclipse.equinox.launcher_1.3.100.v20150511-1540.jar
--launcher.library
plugins/org.eclipse.equinox.launcher.gtk.linux.x86_64_1.1.300.v20150602-1417
-product
org.eclipse.epp.package.rcp.product
--launcher.defaultAction
openFile
-showsplash
org.eclipse.platform
--launcher.XXMaxPermSize
256m
--launcher.defaultAction
openFile
--launcher.appendVmargs
-vmargs
-Dosgi.requiredJavaVersion=1.7
-XX:MaxPermSize=256m
-Xms256m
-Xmx1024m
```

Other useful arguments are (see also [Running Eclipse help page](http://help.eclipse.org/juno/index.jsp?topic=/org.eclipse.platform.doc.user/tasks/running_eclipse.htm)):
  - `-consoleLog` : shows log messages from the Eclipse Java application
  - `-clean` : cleans cached data, bundles, services information

<table><tr><td> Note: <i>Sometimes it is recommended to increase the parameter XX:MaxPermSize.</i> </td></tr></table>

<table><tr><td>Note: <i>Product defines an application to be run. The default Eclipse installation runs <code>org.eclipse.ui.ide.workbench</code>. However, it can be changed. See the OSGi specification (<code>org.osgi.service.application</code>), the Eclipse extension point 

<a href="http://help.eclipse.org/juno/topic/org.eclipse.platform.doc.isv/reference/extension-points/org_eclipse_core_runtime_applications.html"><code>org.eclipse.core.runtime.applications</code></a>

and the product definition.</i></td></tr></table>


### Basic terminology of Eclipse workbench

### Workbench

Represents whole development UI. Displayed usually in a one _Workench window_. It is also referred to as the *desktop development environment*. It contains a *workbench pages* composed of views and editors.

### Perspective

Eclipse IDE provides multiple workbench configurations, called *perspectives*. A perspective defines the organization of the workbench - layout of *views*, *editors*, *menus*, toolbars and their items. 

### Page

Defines mechanism of grouping included parts - views and editors.

### Menus and toolbars

### Views

A view typically shows a structural information, properties, or additional information about the edited document.

### Editors

An editor is used to edit, view, or browse a document (e.g., file, virtual node).

<table><tr><td> Note: Views and Editors are both called <i>Parts</i> in eclipse terminology.</td></tr></table>


### Workspace

It is a core working area (i.e., directory) where your instance of Eclipse is running. It can be changed. It contains a set of various projects.

### Projects

Project is a directory containing the *.project* file describing project's metadata (name, dependencies, builders). The project's directory can be a part of the workspace directory or just linked to a workspace (typically used when the project is a part of a SVN/Hg/Git repository).


[[screens/eclipse-terminology.png]]

### Resources

A resource represents an entity inside the project - it can be mapped to some existing entity (e.g., a file, folder, or a server) or it can be virtual. The Eclipse platform introduces its own resource model and management.

### Eclipse Plug-in

An Eclipse plug-in is an OSGi bundle with additional meta-information stored in the file `plugin.xml` (e.g., extension point definitions). It also brings additional MANIFEST.MF headers (e.g., `Eclipse-BundleShape` for controlling if the plugin should be deployed as a jar file or unpacked).

### Plug-in Project structure

```
simple-eclipse-plugin\
  |-src
  |-lib
  |-META-INF
    - MANIFEST.MF
  - plugin.xml
```

### Extension point

It is a well-defined (via xsd) location in the Eclipse infrastructure which helps plug-ins to contribute into the UI or Eclipse platform.

<!--
<table><tr><td>In Eclipse 4 the views, editors or actions are defined via <i>application model</i> file (.e4xmi). Extension points are used less often.</td></tr></table>
-->

-----

## Plug-in project from existing JAR: `cz.cuni.mff.d3s.nprg044.twitter.api`

  <table><tr><td>Goal: <i>Create an Eclipse plug-in from an existing JAR file</i></td></tr></table>

Why?
If you need to bundle a 3rd party library as an OSGi/Eclipse bundle.

How?
 - unpack `twitter4j-4.0.1.zip`
   - can be downloaded from http://twitter4j.org/
 - create a new plug-in project
   - menu *New > Project > Plug-in from existing JAR*:
    1. select JAR `twitter4j-core-4.0.1.jar`
    1. fill the project name, plug-in name, plug-in ID (must be unique)
    1. uncheck the option 'Unzip JAR archives into project'
 - the wizard will create a new project and setup its MANIFEST.MF
 - revisit MANIFEST.MF
   - tab _Runtime_: hide internal/implementation packages (**internal**)
     - *good practice* is to publish only API packages
 
   <table><tr><td>Note: <i>If you change the project build-path or MANIFEST.MF, they can be resynchronized. In such a case, you can open the file MANIFEST.MF, and on the first tab click on 'Update classpath settings'</i></td></tr></table>
 
-----

## Simple plug-in project: `cz.cuni.mff.d3s.nprg044.twitter.api.test`

  <table><tr><td>Goal: <i>Create a simple plug-in with an activator and log some messages in the activator. Launch the plugin and try to debug it.</i></td></tr></table>

 - Create a new plugin-project
  - menu *New > Project > Plug-in Project*:
    1. fill the project name: `cz.cuni.mff.d3s.nprg044.twitter.api.test`
    1. fill
      - plug-in ID (should be unique): `cz.cuni.mff.d3s.nprg044.twitter.api.test`,
      - plug-in name: `Twitter API test`
      - enable the *Generate an activator* check box
      - rename the `Activator` class to `TwitterTestActivator`
        - Activator is a class that handles the plug-in life-cycle (start/stop)
          - it is created when the plug-in's class is required
          - it is possible to specify an exception using the `exclude/include` directive in `MANIFEST.MF`
            - see [Bundle Activation](http://wiki.eclipse.org/Lazy_Start_Bundles)
 - Edit MANIFEST.MF and add the plug-ins `cz.cuni.mff.d3s.nprg044.twitter.api` and `cz.cuni.mff.d3s.nprg044.twitter.auth` to Dependencies
   - Download the bundle `cz.cuni.mff.d3s.nprg044.twitter.auth` from the git repository and add `twitter4j.properties` (the file contains user credentials) to the root of the bundle.
 - Edit the code of `TwitterTestActivator` and put `System.out.println` calls into the constructor, start and stop methods.
   - <table><tr><td>Hint: start typing <code>sys</code> and then press <i>Ctrl+space</i>, the template dialog will be shown and you can select the required option (e.g., <code>System.out.println</code>)</td></tr></table>
 - Append the method `showUserStatus()`
```java
protected void showUserStatus(String username) {
    try {
        Twitter twitter = TwitterAuthUtil.getTwitterInstance();		
        User user = twitter.showUser(username);
        if (null != user.getStatus()) {
            System.out.println("@" + user.getScreenName() + " - " + user.getStatus().getText());
        } else {
            // the user is protected
            System.out.println("@" + user.getScreenName() + " - <PROTECTED>");
        }            
    } catch (TwitterException te) {
        te.printStackTrace();
    }		
}
```
  - <table><tr><td>Hint: press <i>Ctrl+o</i> to add all required imports.</td></tr></table>

### Run the plug-in

To run the plug-in, it is necessary to create a *Launch configuration* that provides an environment necessary to execute the plug-in (recall - Eclipse plug-in is an OSGi bundle which needs the OSGi framework to run).

There are several types of launch configurations (depends on the installed plug-ins):
  - Java application
  - Eclipse application
  - OSGi application
  - ...

Launch configuration can be used in two modes:
  - regular run
  - debugging

### Create launch configuration

 - *Toolbar > Run > Launch configurations*
 - Create a new *Eclipse application* launch configuration:
  1. tab - a new Eclipse instance workspace location
  1. tab - VM arguments
  1. tab - plugins which will be deployed into a new Eclipse (so called *target platform*):
    - default configuration is OK, but you can specify your own Eclipse configuration:
      - Select *Plug-ins selected below only*
      - Click on *Deselect all*
      - Select only `cz.cuni.mff.d3s.nprg044.twitter.api.test`
        <table><tr><td>Unfortunately, in current version of Eclipse you have to also manually select `org.eclipse.pde.core` and `org.eclipse.ui.ide.application` plugins and check <i>Include optional dependencies when computing required plug-ins</i>.</td></tr></table>
      - Click on *Add required plug-ins only*
        - only your plug-in and its dependencies will make a *target platform* of the new Eclipse
 - click on *Run*

 <table><tr><td>Hint #1: If your plug-in is not started then look at the status of the plug-in in the <i>Plug-in Registry</i> view. To start a stopped plug-in, it is necessary to enable advanced properties in the context menu of the view.</td></tr></table> 
 
 <table><tr><td>Hint #2: If your plug-in is not started, look at <i>Error View</i> (<i>Window &gt; Show View &gt; Error Log</i>)</td></tr></table> 
 
 <table><tr><td>Hint #3: You can also use the OSGi console, to observe a state of the running Eclipse platform. See <i>Console View</i>, select <i>Open Console</i> icon, option <i>Host OSGi Console</i>.</td></tr></table> 

 <table><tr><td>Hint #4: For tracking plug-in dependencies, it is possible to use the views <i>Plug-ins</i> or <i>Target Platform State</i>.</td></tr></table> 
     
### Debugging

 - *Toolbar >  Debug > Launch configurations*
 - The definition is the same as in the case of the *Run configuration*, or you can reuse an existing one.

 - Plug-in can be debugged in the same way as a regular Java-application.
 - You can
  - define breakpoints
  - observe the state of program variables
  - watch threads
  - ...

----

## Commands

A *command* represents an activity which can be launched from different places in the Eclipse UI.
It is handled by a *handler* according to a context (e.g., a selected object, active editor or a view).
Furthermore, a command can have associated key-bindings which are also activated according to a context.

  <table><tr><td>Note: <i>Newest approach in Eclipse 4 is to declare the commands and handlers in `.e4xmi` model file and define the implementation of the commands in POJO classes. Older approach in Eclipse 3.X was to declare them in `org.eclipse.ui.commands` and `org.eclipse.ui.handlers` extension points and define implementation in class inheriting from `AbstractHandler`. Even older approach was based on `actions`.</i></td></tr></table>

Commands are defined in model fragment definition file (`.e4xmi`) via model fragments with feature names:
  - `commands` - commands definition
  - `categories` - commands category definition
  - `handlers` - definition of a handler for a given command. The handler  has a method annotated with `Execute` annotation.
  - `bindings` - associate a given key shorcut with a command.
  - `menuContributions` - define a location in the Eclipse UI where the command is shown.

Each feature has field `Extended Element ID` that has to be set to `org.eclipse.e4.legacy.ide.application`.

Fragment file has to be specified as an extension in the `plugin.xml` file. Make sure that the `plugin.xml` in tab `Extensions` contains extension with ID `cz.cuni.mff.d3s.nprg044.twitter.commands.fragment` and child node with uri `fragment.e4xmi` (model fragment file).

### Commands contribution

The model fragment `menuContribution` defines a place where the command contributes. 
The location is defined via Parent-ID and Position.
The `Parent-ID` can be:
  - menu: valid root of a menu, the constant `org.eclipse.ui.main.menu` constant is defined for the main menu
  - popup: to contribute to a context pop-up menu (right-click). For contribution to all pop-up menus the constant `popup=` can be used

To add commands to toolbar, use model fragment `trimContributions`.
  - main toolbar has the constant `org.eclipse.ui.main.toolbar`

Placement-modifiers are used for field Position and represent a position in the given menu/toolbar/popup - for example, `after=additions`, `before=window`.

## Plug-in defining commands: `cz.cuni.mff.d3s.nprg044.twitter.commands`

  <table><tr><td>Goal: <i>Define a plug-in which will provide an action showing the user status</i></td></tr></table>

  - create a new plug-in project `cz.cuni.mff.d3s.nprg044.twitter.commands`
  - add New Model Fragment into the project (leave the file name `fragment.e4xmi`) 
  - make sure that that the `plugin.xml` file contains extension with point `org.eclipse.e4.workbench.model`
  - tab *Dependencies*:
    - add the packages `cz.cuni.mff.d3s.nprg044.twitter.auth`, `org.eclipse.e4.core.di.annotations`, `org.eclipse.jface.dialogs`, `org.eclipse.jface.window`, `org.eclipse.swt.widgets`, `twitter4j` and `twitter4j.api`
  - in `fragment.e4xmi`:
   - add the model fragment with Feature Name `categories` and Extended Element ID `org.eclipse.e4.legacy.ide.application` (if not mentioned otherwise, Extended Element ID will always use this value)
     - make sure that ID is filled, add name `Twitter commands` and description
   - add the model fragment with Feature Name `commands`
     - define a command `cz.cuni.mff.d3s.nprg044.twitter.commands.command.showUserStatus` with the name *Show user status*, fill the name and description and select the right category.
   - add the model fragment `handlers`
     - define a new handler for the given command `cz.cuni.mff.d3s.nprg044.twitter.commands.command.showUserStatus`
     - implement the handler class (click on the link *Class URI*):
```java
public class ShowUserStatusHandler {

	@Execute
	public void execute(Shell shell) {
		// create simple input dialog
		InputDialog inDialog = new InputDialog(shell, "Twitter status", "Write Twitter username:", "vtipy", null);

		// open the window and check result
		if (inDialog.open() == Dialog.OK) {
			// get the string written by the user
			String username = inDialog.getValue();

			// get twitter status of the user
			String status = getUserStatus(username);

			// show message to the user
			MessageDialog.openInformation(shell, "Twitter Status", status);
		}
		
		return null;
	}

	protected String getUserStatus(String username) {
		String result = null;

		try {
			// initialize twitter library and get the main handle
			Twitter twitter = TwitterAuthUtil.getTwitterInstance();

			// get information about the user
			User user = twitter.showUser(username);

			if (user.getStatus() != null) {
				// print user's status
				result = "@" + user.getScreenName() + " - " + user.getStatus().getText();
			} else {
				// the user is protected
				result = "@" + user.getScreenName() + " - <PROTECTED>";
			}
		} catch (TwitterException te) {
			te.printStackTrace();
		}

		return result;
	}
}
```
   - add the model fragment `bindings`
    - define a new *KeyBinding*, add sequence (e.g., M1+6 means Ctrl+6), select previously defined command
   - add the model fragment `menuContribution`
    - add new *Menu Contribution*
      - set *Parent-ID* to `org.eclipse.ui.main.menu` and *Position* to `after=additions`
      - add new *Menu* subelement called *Twitter*
       - add new *Handled Menu Item* and select *Command* `cz.cuni.mff.d3s.nprg044.twitter.commands.command.showUserStatus`
    - add the model fragment *trimContributions*
      - add *Trim Contribution*, set *Parent-ID* to `org.eclipse.ui.main.toolbar` and *Position* to `after=additions`
        - add new *Toolbar* subelement
          - add new *Handled Tool Item* subelement for command `cz.cuni.mff.d3s.nprg044.twitter.commands.command.showUserStatus`
            - define its icon and tool-tip

  <table><tr><td>Note: <i>If the model editor shows gray area on the right side, try resizing the area (this is a bug of the current editor https://bugs.eclipse.org/bugs/show_bug.cgi?id=481851 ).</i></td></tr></table>


  <table><tr><td>Note: <i>A good practice is to define elements' IDs hierarchically with meaningful parts, e.g., <code>cz.cuni.mff.d3s.nprg044.twitter.commands.AuthorizeUser</code>.</i></td></tr></table>

<!--
See the reference documentation for the interface `org.eclipse.ui.ide.IIDEActionConstants` to find location URIs for the standard menus (File, Search, Window, etc).
-->

### Your tasks (exercise)

  1. Try to add new sub-menus for timeline management and user-management
  1. Add the *About action* into the main *Help* menu.
  1. Add the *About action* into all pop-up menus

## Useful Hints

It is useful to learn basic shortcuts to speed up Eclipse development:
  - Open type - *Ctrl+Shift+T*
  - Open resource - *Ctrl+Shift+R*
  - Show the inheritance tree of a selected element - *Ctrl+T*
  - Quick fix (on the line marked by error/warning) - *Ctrl+1*
  - Maximize editor - *Ctrl+M*
  - Go to line - *Ctrl+L*
  - Refactor the name - *Alt+Shift+R*
  - Open type's methods (in the editor) - *Ctrl+O*
  - Plug-in spy - shows more information about the selected element (ID, implementation class) - *Alt+Shift+F1*

Useful views:
  - Plug-in registry view - shows deployed plugins, their state, dependencies, allows to start/stop a plugin.


## Recommended reading & links

  - Lars Vogel: *Eclipse IDE  Tutorial*, http://www.vogella.de/articles/Eclipse/article.html
  - Lars Vogel: *Eclipse Shortcuts*, http://www.vogella.de/articles/EclipseShortcuts/article.html
  - Eclipse Wiki: Menu contributions (location URI), http://wiki.eclipse.org/Menu_Contributions