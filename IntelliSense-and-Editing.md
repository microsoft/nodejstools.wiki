NTVS IntelliSense provides helpful info about code to help you quickly understand and write Node.js programs.

* [IntelliSense in Node.js Tools 1.1 and 1.0](#intellisense-on-ntvs-11-and-10)
* [IntelliSense in Node.js Tools 1.2](#intellisense-on-ntvs-12)


# IntelliSense on NTVS 1.1 and 1.0 (ES5 IntelliSense)
NTVS exposes three helpful sources of IntelliSense while writing your program: completions, signature help, and quick info.

NTVS 1.1 uses a static analysis engine by default. This offers a rich and comprehensive IntelliSense experience for ECMAScript code, but also can use a lot of memory and cpu. If you are running into performance problems with NTVS or are working with ES6 code, try upgrading to NTVS 1.2+ or try enabling [ES6 IntelliSense Preview on NTVS 1.1](ES6-IntelliSense-Preview-in-NTVS-1.1).

### Completions
Completions are a list of words shown while typing and can be used to quickly complete names or expressions. The words shown are based on the context and are filtered to avoid showing options that are incorrect or distracting. Completions can be shown at any time by pressing Ctrl+J or Ctrl+Space, or may be triggered automatically.

![Simple completion](Images/CompletionSimple.png)

(To prevent completions from appearing automatically, disable `Tools -> Options -> Text Editor -> Node.js -> General -> Auto list members`. You can still manually show completions by pressing Ctrl+J or Ctrl+Space.)

With a list open, you can search for the completion you want using the arrow keys, the mouse, or by continuing to type. As you type more letters, the list is further filtered to show likely completions.

Member completions are shown automatically when you type a period after a variable or value, and will display the members of the potential values. 

The 'require' argument completion is shown automatically after typing `require` followed by an opening parenthesis, and displays the list of available modules.

![require('') completion](Images/CompletionRequire.png)

By default, only the core Node.js modules and file modules from node_modules are shown in the list. To show modules in the project itself, type period after the opening parenthesis.

![require('./') completion](Images/CompletionRequireDot.png)

### Signature help
Signature help is displayed when writing a function call, and includes any documentation and parameter information that is available. Signature help appears automatically after typing the '(' in a function call, and can be displayed at any time by pressing Ctrl+Shift+Space inside a function call.

![Signature help](Images/SignatureHelp.png)

(To stop automatically showing signature help, disable `Tools -> Options -> Text Editor -> Node.js -> General -> Parameter information`. You can still manually display signature help by pressing Ctrl+Shift+Space.)

### Settings
The new analysis engine introduced in NTVS Beta 2 should do a better job of providing completions in larger projects and should be faster to provide those completions.

You can change the amount of CPU time and memory used or disable it completely in `Tools -> Options -> Text Editor -> Node.js -> IntelliSense`.


# IntelliSense on NTVS 1.2
NTVS 1.2 offers the same completions, signature help, and quick info as NTVS 1.1, but uses the new Typescript based Salsa analysis engine by default. Salsa offers much better performance and supports ES6 language features.

### IntelliSense Modes
NTSV 1.2 has two primary IntelliSense modes: `ECMAScript 6` and `ECMAScript 5`. You can switch between these modes in `Tools -> Options` and then `Text Editor -> Node.js -> IntelliSense`

`ECMAScript 6` is the modern IntelliSense experience. It is recommended for all users, as it supports ES6 code and is more performant.

![NTVS 1.2 IntelliSense modes](Images/12-es6-intellisense-options-pane.PNG)

`ECMAScript 5` is the legacy IntelliSense experience, offering the same features as NTVS 1.1 and 1.0. This will use our old static analysis engine by default. We strongly recommend against using this mode, unless you are come from NTVS 1.1 and `ECMAScript 6` does not support a feature you rely on.

![NTVS 1.2 IntelliSense modes](Images/12-es5-intellisense-options-pane.PNG)


### Automatic Typings Acquisition
In ECMAScript IntelliSense mode, NTVS will attempt to automatically download and save typings info to your project. This metadata significantly improves the IntelliSense experience.

[See this page for more info about automatic typings acquisition](Automatic-Typings-Acquisition).