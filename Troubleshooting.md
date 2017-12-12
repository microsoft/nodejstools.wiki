> 🎵**Note:** This documentation is outdated at this point, especially when using the Node tools in Visual Studio 2017.
We're working on update docs, and will redirect you to those when they're ready.

# Live Diagnostics Info
The NTVS live diagnostics allow you to collect information about how NTVS is performing and any errors it has encountered. This is useful when reporting issues and when investigating problems.

To enable live diagnostics, open `Tools -> Node.js Tools -> Diagnostic Info`, and check `Enable Node.js Tools Live Diagnostics output pane`.

![image](https://cloud.githubusercontent.com/assets/762848/9069314/685274da-3a9d-11e5-9c9b-4f539c7a6690.png)

Then, during your debug sessions, output will be available in the **Node.js Tools Live Diagnostics** output pane

![image](https://cloud.githubusercontent.com/assets/762848/9069425/01571078-3a9e-11e5-9224-1d8b95016ecf.png)

When you run into an issue, you can just copy and paste the last debug session output into a window (each debug session begins with a bunch of `------`s.


# High Memory Usage Workarounds
* Change Intellisense levels (Tools -> Options -> Text Editor -> Node.js -> IntelliSense):
  * Try switching to use ES6 Preview Intellisense in NTVS 1.2 Alpha.
  * Try disabling IntelliSense 
* If IntelliSense is to blame, try disabling IntelliSense for a specific package if you think that may be causing the issue. See [Ignoring Directories for Analysis](http://nodejstools.codeplex.com/wikipage?title=Projects#ignoring-directories-for-analysis) for full details. We recommend ignoring
  * bower_components
  * node_modules\core-js
* Disable ReSharper (we are working with the ReSharper team to address the [memory/perf issues](http://nodejstools.codeplex.com/workitem/1584))
* Disable McAfee on-access scanning for your global npm directory and project directory. 
* Try marking your client-side code files using the "content" build action - see [Editing Client Side JavaScript from Node.js](http://nodejstools.codeplex.com/wikipage?title=Projects#editing-client-side-javascript-from-nodejs) for more details

# NPM MAX_PATH Workarounds
See https://github.com/Microsoft/nodejs-guidelines/blob/master/windows-environment.md#max_path-explanation-and-workarounds for details