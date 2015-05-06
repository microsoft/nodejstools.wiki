# The Editor
When developing, most of your time is spent in the text editor. Node.js Tools provides a rich editor with functionality to help you be more productive, such as syntax highlighting, identifier and member completion, signature help, method overrides, and search and navigation. A background analysis engine runs your code in the background to determine the possible members of each variable, ensuring that the information provided is accurate and up to date.

This section will cover the most commonly used editor features in more detail.

## IntelliSense
IntelliSense exposes results of analyzing your programs in three different forms: completions, signature help, and quick info.

### Completions
Completions are shown as a list of words that may be entered at your current location. The lists are based on the context and are filtered to avoid showing options that are incorrect or distracting. Completions can be shown at any time by pressing Ctrl+J or Ctrl+Space, or may be triggered automatically by certain functions (such as require) or operators (such as a period / full stop).

![Require completions](http://www.codeplex.com/Download?ProjectName=nodejstools&DownloadId=760462)

By default, only the core Node.js modules and file modules from node_modules are shown in the list. To show modules in the project itself, type period after the opening parenthesis.

![In-project require completions](http://www.codeplex.com/Download?ProjectName=nodejstools&DownloadId=760482)

### Signature help
Signature help is displayed when writing a function call, and includes any documentation and parameter information that is available. Signature help appears automatically after typing the '(' in a function call, and can be displayed at any time by pressing Ctrl+Shift+Space inside a function call.

![Signature help](http://www.codeplex.com/Download?ProjectName=nodejstools&DownloadId=883529)

(To stop automatically showing signature help, disable Tools -> Options -> Text Editor -> Node.js -> General -> Parameter information. You can still manually display signature help by pressing Ctrl+Shift+Space.)

### Settings
The new analysis engine introduced in NTVS Beta 2 should do a better job of providing completions in larger projects and should be faster to provide those completions.

You can change the amount of CPU time and memory used or disable it completely in Tools -> Options -> Text Editor -> Node.js -> IntelliSense.
