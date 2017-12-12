> 🎵**Note:** This documentation is outdated at this point, especially when using the Node tools in Visual Studio 2017.
We're working on update docs, and will redirect you to those when they're ready.

## IntelliSense and Editing
### Difference between Browser-land and Node.js-land Code
There are slight differences between browser-side JavaScript and Node.js. The biggest difference you'll notice is global objects and global scope. 

In browser-land, the [window object](http://www.w3schools.com/jsref/obj_window.asp) and all of it's properties, methods, and events are part of the global scope. This means that wherever you are, identifiers such as 'window', 'document', 'onclose', etc. will be available to you.

In Node-land, there are different global objects (such as 'global', 'process', etc.), as defined in the [Node.js documentation](https://nodejs.org/api/globals.html).

### Customizing Browser and Node.js IntelliSense modes
By default NTVS will only display completions for Node.js-land JavaScript, not for browser-land JavaScript. You can modify these settings as follows:

1. Right click the file in **Solution Explorer**, and selecting **Properties**. 
2. Change the **Build Action** to:
  * **Content** for Browser-side completions
  * **Compile** for Node.js-land completions
3. Close and re-open the editor tab associated with the file if it was already open

Now this whole process can be a little burdensome if you're working with a bunch of files, so in an effort to make this feature more discoverable and easier to use, we've introduced an explicit node/browser label on folders containing javascript files. Additionally, you can right click on any directory, and select **Set as Content (browser code)** or **Set as Compile (Node.js code)** to toggle between modes.

![image](https://cloud.githubusercontent.com/assets/762848/8736352/993ad70c-2bcc-11e5-9af8-545e2ff01925.png)

And of course, if you want to turn the labels off once you've configured your project, there's an option to do so in:

**Options > Node.js Tools > Show labels denoting browser and Node.js code in Solution Explorer**

### Customizing Browser and Node.js Editing/Formatting Options
Node.js-land code and Browser-land code use different formatting options.
* **Browser-land** options are available in **_Tools -> Options -> Text Editor ->_ JavaScript**
* **Node.js-land** options are avaialble in **_Tools -> Options -> Text Editor ->_ Node.js**

*But why?! Why are they in different places?* [Here be dragons :smiley:](https://github.com/Microsoft/nodejstools/issues/344#issuecomment-126981409)

## Debugging
NTVS is designed to debug Node.js code only. For client-side code debugging, you can use your browser F12 debug tools You can also use the built-in Visual Studio JavaScript debugger that works with Internet Explorer. Unlike ASP.NET projects, we don't have automatic attach to IE when launching a web project (this is [feature request](https://nodejstools.codeplex.com/workitem/547)). But you can still do Debug -> Attach to Process, select iexplore.exe, and make sure that you're using the Script code type, to get the same effect.