Manual testing matrix and test scenarios for NTVS 1.2


# Setup

1. Windows versions:
  1. Windows 7
  2. Windows 8.1
  3. Windows 10

2. Install Visual Studio, select custom settings, and make sure the Web Tools component is checked during the install.
  1. Visual Studio 2015 RTM
    1. Community
    2. Enterprise (and Pro)
    3. Express for Web
  2. Visual Studio 2015 + Update 1
    1. Community
    2. Enterprise (and Pro)
    3. Express for Web
  3. Visual Studio 2015 + Update 2
  4. Visual Studio 2015 + Update 3

3. Language settings
  1. English VS on English Windows
  2. Chinese VS on English Windows
  3. German VS on English Windows
  4. English VS on Chinese Windows
  5. Chinese VS on Chinese Windows
  6. English VS on German Windows
  7. German VS on English Windows

4. TypeScript extension [optional, but required for TypeScript-based projects]:
  1. Visual Studio 2015: http://download.microsoft.com/download/6/D/8/6D8381B0-03C1-4BD2-AE65-30FF0A4C62DA/TS1.6.2-D14OOB.23313.00/TypeScript_Full.exe
  2. Visual Studio 2013: http://download.microsoft.com/download/4/4/3/443F86B7-A89F-48E6-AC96-0AAC2A910A29/TS1.6.2-VUOOB.40914.00/TypeScript_Dev12.exe 
  3. Visual Studio 2012: https://visualstudiogallery.msdn.microsoft.com/ac357f1e-9847-46ac-a4cf-520325beaec1
5. Node.js Tools for Visual Studio (NTVS)
  1. Visual Studio 2015: https://github.com/Microsoft/nodejstools/releases/download/v1.1.Dev-9.17.2015/NTVS.Dev.2015-09-17.VS.2015.msi 
  2. Visual Studio 2013: https://github.com/Microsoft/nodejstools/releases/download/v1.1.Dev-9.17.2015/NTVS.Dev.2015-09-17.VS.2013.msi 
  3. Visual Studio 2012: https://github.com/Microsoft/nodejstools/releases/download/v1.1.Dev-9.17.2015/NTVS.Dev.2015-09-17.VS.2012.msi 
6. Install Node.js (test all versions) 
  * Node.js v5.0.0 x86: https://nodejs.org/dist/v5.0.0/node-v5.0.0-x86.msi
  * Node.js v5.0.0 x64: https://nodejs.org/dist/v5.0.0/node-v5.0.0-x64.msi
  * Node.js v4.2.2 x86: https://nodejs.org/dist/v4.2.2/node-v4.2.2-x86.msi
  * Node.js v4.2.2 x64: https://nodejs.org/dist/v4.2.2/node-v4.2.2-x64.msi
  * Node.js v0.12.7 x86: https://nodejs.org/dist/v0.12.7/node-v0.12.7-x86.msi 
  * Node.js v0.12.7 x64: https://nodejs.org/dist/v0.12.7/x64/node-v0.12.7-x64.msi 
7. Install Azure Tools [optional, but required for web publishing support]
  1. Azure Tools for VS 2015: http://go.microsoft.com/fwlink/?LinkId=534216 
  2. Azure Tools for VS 2013: http://go.microsoft.com/fwlink/p/?linkid=323510 
  3. Azure Tools for VS 2012: http://go.microsoft.com/fwlink/p/?linkid=323511 
8. [OPTIONAL] Other extensions
  1. Web Essentials
    1. VS 2015: https://visualstudiogallery.msdn.microsoft.com/ee6e6d8c-c837-41fb-886a-6b50ae2d06a2 
    2. VS 2013: http://visualstudiogallery.msdn.microsoft.com/56633663-6799-41d7-9df7-0f2a504ca361 
    3. VS 2012: http://visualstudiogallery.msdn.microsoft.com/07d54d12-7133-4e15-becb-6f451ea3bea6 
  2. ReSharper: https://www.jetbrains.com/resharper/ 

### Make sure everything installed OK
* Walk through [“Let’s make sure everything installed OK” steps in docs](https://github.com/Microsoft/nodejstools/wiki/Install-Node.js-and-get-started-with-NTVS#lets-make-sure-everything-installed-ok)

# Scenarios

### Create New Project
Checks creation of new NTVS projects from templates.

##### Prerequisites
None

##### Testing

* Go to `File -> New -> Project`

* Select the `Templates -> JavaScript -> Node.js -> Starter Azure Node.js Express 3` template

* Save the new project in `c:\src` as `NewNodeJavascriptAzureProject` (delete any existing projects with this name if they exist)

    - [ ] **⭐Expected:** New project should open in Visual Studio without any error messages.

* Wait for ```npm install``` to finish executing in the background (see details in the Output npm pane) 

    - [ ] **⭐Expected:** Results of npm install command are printed to output pane.
    - [ ] **⭐Expected:** No error messages were printed to the output pane.
    - [ ] **⭐Expected:** `express`, `jade` and `stylus` are listed under the `npm` node of the solution explorer.

##### Other Cases 💼
Also run through this entire scenario using a new Typescript project, from the template:  `Templates -> TypeScript -> Node.js -> Starter Azure Node.js Express 3`

----

### Basic Usage
Checks basic running and debugging functionality.

##### Prerequisites
Complete after *Create New Project*, and make sure to run this scenario for all cases of that scenario.

##### Testing
* Set a breakpoint in app.js on the line (or app.ts):

```js
var app = express()
```

* Set a breakpoint in `routes\index.js` (or `routes\index.ts`) at the line that begins with:

```js
res.render('index'
```

* F5 to start debugging

    - [ ] **⭐Expected:** Ensure the browser launches (http://localhost:1337)
    - [ ] **⭐Expected:** The first breakpoint is `app` is hit.

* Continue program execution.

    - [ ] **⭐Expected:** The breakpoint in `routes/index` is hit.

* Continue program execution.

    - [ ] **⭐Expected:** In the browser, the page now loads successfully.

---

### Basic Debugger Stepping 
Checks basic debug stepping

##### Prerequisites
Create a new, blank console Javascript application.

##### Testing
* In `index.js`, enter the following text:

```js
function count(remaining) {
    if (remaining <= 0)
        return 0;
    return remaining + count(remaining - 1);
}

var sum = 0;
sum = count(3);
sum = count(5);
```

* Set a breakpoint in `count` on the line `sum = count(3);`
* Start debugging the program.
    - [ ] **⭐Expected:** Program runs to the line `sum = count(3);`

* Hover over the `sum` variable in the source text.
    - [ ] **⭐Expected:** A value of `3` is displayed. 

* Hit `step over` in the debugger:
    - [ ] **⭐Expected:** the program continues to the line `sum = count(5);`
    - [ ] **⭐Expected:** Hovering over `sum now shows a value of `6`. 

* Now hit `step into` in the debugger.
    - [ ] **⭐Expected:** The debugger is now on the first line of the `count` function.
    - [ ] **⭐Expected:** The callstack window lists an entry for `count` at the top of the stack.
    - [ ] **⭐Expected:** The value of remaining is 5.

* Hit `step over` to get to the line `return remaining + count(remaining - 1);` and then hit `step into` again
    - [ ] **⭐Expected:** The debugger is now on the first line of the `count` function again.
    - [ ] **⭐Expected:** The callstack window list two entries for count on the top of the stack.
    - [ ] **⭐Expected:** The value of remaining is now 4.


* Hit `step out` in the debugger:
    - [ ] **⭐Expected:** The debugger is now on the last line of the `count` function.
    - [ ] **⭐Expected:** The callstack window lists one entry for `count` at the top of the stack.
    - [ ] **⭐Expected:** The value of remaining is 5.

* Hit `step out` once again:
    - [ ] **⭐Expected:** The debugger is now on the line `sum = count(5)`
    - [ ] **⭐Expected:** The callstack does not have any entries for count.

* Hit `step over` once:
    - [ ] **⭐Expected:** The debugger is now on the line after `sum = count(5)`
    - [ ] **⭐Expected:** The value of sum is `15`

---

### Profiling 
Checks basic profiling functionality.

##### Prerequisites
Complete after *Create New Project*, and make sure to run this scenario for all cases of that scenario.

##### Testing
* Walk through the “Profiling” and “Start your profiling session” sections in the Profiling docs.

    - [ ] **⭐Expected:** Verify results look like they do in these screenshots: [screenshot 1](Profiling#profiling), [screenshot 2](Profiling#start-your-profiling-session)

---

### Npm Management using GUI
Checks that management of Node packages using the NPM GUI.

##### Prerequisites
Complete after *Create New Project*, and make sure to run this scenario for all cases of that scenario.

##### Testing
* Walk through the ["Browsing/Installing new npm packages in the GUI" documentation](https://github.com/Microsoft/nodejstools/wiki/Npm-Integration#browsinginstalling-new-npm-packages-in-the-gui)

##### Other Cases 💼
Try switching to VS themes and running through the scenario again. Make sure things are readable and nothing looks out of place in the NPM window.

---

### Test Explorer
Ensure that the test explorer works as expected.

##### Prerequisites
Complete after *Create New Project*, and make sure to run this scenario for all cases of that scenario.

##### Testing
* Walk through the [Test Explorer documentation](https://github.com/Microsoft/nodejstools/wiki/Test-Explorer#test-explorer)

---- 

### Basic Intellisense
Checks that basic IntelliSense functions as expected.

##### Prerequisites
Complete after *Create New Project*, and make sure to run this scenario for all cases of that scenario.

##### Testing

* Go to `Tools -> Options` and then `Text Editor -> Node.js -> IntelliSense`.
    * Ensure you are in the `ECMAScript 6` IntelliSense mode (listed at the top of the options page). Switch to it if you are not. 

* Create a new directory named `hello`.
* Right click on the directory to add a new javascript item `item1.js`

    - [ ] **⭐Expected:** `hello/item1.js` file should now exist and be open in editor.

* Type `process.` in the `hello/item1.js` file

    - [ ] **⭐Expected:** After typing the `.`, you should see a list of completions.

* Change `hello/item1.js` to:

```js
var fs = require('fs');
fs.
``` 
 
- [ ] **⭐Expected:** List of completions should be displayed after typing the `.` in `fs.`

* Change `hello/item1.js` to:

```js
module.exports.a = 3;
module.exports.b = "hi";
``` 

* Back in `app.js`, add the following at the end of the file:

```js
var item = require('./hello/item1');
item.
```

- [ ] **⭐Expected:** List of completions should be displayed after typing the `.` in `item.`, starting with `a` and `b`.

##### Other Cases 💼
Switch to `ECMAScript 5` intellisense in `Tools -> Options` and then `Text Editor -> Node.js -> IntelliSense` and make sure `Full IntelliSense` is selected. Start the scenario from scratch and try running through it again.

---

### Interactive Window in Simple Project
Interactive window can evaluate expressions and run simple npm commands.

##### Prerequisites
Complete after *Create New Project*, and make sure to run this scenario for all cases of that scenario.

##### Testing
* With an open project.
* Open the Node.js Interactive Window using `Ctrl+K`, `N`
     - [ ] **⭐Expected:** Node.js Interactive window should now be open with no error messages.

* Run `var a; a = [1, 2, 3].map(function(x) { return x * x; })`
    - [ ] **⭐Expected:** The result `[ 1, 4, 9]` is printed

* Press the up arrow.
    - [ ] **⭐Expected:** The previous command (`var a; a = [1, 2, 3].map(function(x) { return x * x; })`) should now be in the active buffer.

* Clear the active buffer and enter `a`.
    - [ ] **⭐Expected:** The result `[ 1, 4, 9]` is printed again.

* Run `.npm install azure --save-dev` in the interactive window and wait for the command to complete
    - [ ] **⭐Expected:** There are no error or warning messages.
    - [ ] **⭐Expected:** The output is readable and doesn’t include any odd characters.
    - [ ] **⭐Expected:** An entry for `azure` is now listed in the `npm -> Dev` node in Solution Explorer.

---

### Interactive Window without any open Projects
Interactive window can evaluate expressions when no projects are loaded

##### Prerequisites
None


##### Testing
* Without any open project (such as first boot of VS)
* Open the Node.js Interactive Window using `Ctrl+K`, `N`
     - [ ] **⭐Expected:** Node.js Interactive window should now be open with no error messages.

* Run `var a; a = [1, 2, 3].map(function(x) { return x * x; })`
    - [ ] **⭐Expected:** The result `[ 1, 4, 9]` is printed

---

### Automatic Typings Acquisition for new Javascript Project

##### Prerequisites
Make sure `ECMAScript 6` IntelliSense is enabled in `Tools -> Options` and then `Text Editor -> Node.js -> IntelliSense`

##### Testing
* Go to `File -> New -> New Project`

* Select the `Templates -> JavaScript -> Node.js -> Basic Node.js Express 4 App` template

* Save the new project in `c:\src` as `NewNodeExpressApp` (delete any existing projects with this name if they exist)

    - [ ] **⭐Expected:** New project should open in Visual Studio without any error messages.

* Wait for `npm install` to complete:

     - [ ] **⭐Expected:** [A yellow bar like this should show up in the solution explorer](https://github.com/Microsoft/nodejstools/wiki/Automatic-Typings-Acquisition)
     - [ ] **⭐Expected:** A `typings` file should have been added to the project and included in Visual Studio. Verify that it contains files for `node` and `express`

* Open the  `app.js` top level file.

* At the end of the file, type `path.`
    - [ ] **⭐Expected:** After typing the `.`, you should see a list of completions for `path`, including `basename` and `delimiter`

* Now type `app.`
    - [ ] **⭐Expected:** After typing the `.`, you should see a list of completions for the express app, including `all` and `apply`

##### Other Cases 💼
* Turn off Automatic typings acquisition in  `Tools -> Options` and then `Text Editor -> Node.js -> IntelliSense` with `Automatically add IntelliSense typings folder to Node.js project`. Try running through the same scenario. You should NOT see a yellow warning and a `typings` file should NOT be included in the project now.

* Switch to `ECMAScript 5` IntelliSense in `Tools -> Options` and then `Text Editor -> Node.js -> IntelliSense` and try running through the same scenario. You should NOT see a yellow warning and a `typings` file should NOT be included in the project now.

* Try creating an Express typescript project instead of a Javascript project. Typings should not be downloaded.

* Try Disabling the `Show status bar after adding typings` option and running the scenario again. A typings folder should be downloaded but no yellow status message should appear. 

---

### Typings  are Automaticlly Acquired for newly installed packages.

##### Prerequisites
Make sure that *Automatic Typings Acquisition for new Javascript Project* works first.

Make sure `ECMAScript 6` IntelliSense is enabled in `Tools -> Options` and then `Text Editor -> Node.js -> IntelliSense`

##### Testing
* In current project.
* Open the `Node.js interactive Window`: `Tools -> Node.js Tools -> Node.js Interactive Window`
* Run `.npm install underscore --save` in the interactive window and wait for the command to complete.
    - [ ] **⭐Expected:** `underscore` should now be listed in the `npm` node of the Solution Explorer.

* Check that typings were also installed for `underscore`
    - [ ] **⭐Expected:** In the `typings` directory, there is a folder called `underscore` containing a file called `underscore.d.ts`.
    - [ ] **⭐Expected:** The `underscore.d.ts` file is also included in the project.

* Open any Javascript file.

* At the end of the file, type:
```js
var _ = require('underscore');
_.
```
- [ ] **⭐Expected:** After typing the `.`, you should see a list of completions for `underscopre`, including `apply` and `first`

##### Other Cases 💼
Typings acquisition should not happen the same case listed in *Automatic Typings Acquisition for new Javascript Project*.

---