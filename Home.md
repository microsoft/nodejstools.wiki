> 🎵**Note:** This documentation is outdated at this point, especially when using the Node tools in Visual Studio 2017.
We're working on update docs, and will redirect you to those when they're ready.

# Getting Started
* [NTVS Installation](Installation)
* [Install Node.js and get started with NTVS](Install-Node.js-and-get-started-with-NTVS)
* Tutorials and Walkthroughs
    * [NTVS Overview video](https://www.youtube.com/watch?v=W_1_UqUDx2s) - fast-paced overview of NTVS with @DinoViehland (outdated, but still good)
    * [Node.js and NTVS Walkthrough (Channel 9)](https://channel9.msdn.com/Blogs/Seth-Juarez/Nodejs-Tools-for-Visual-Studio) - discussion and walkthrough of Node.js/NTVS with @mousetraps
    * [Tutorial: Build a Node.js powered chatroom web app in NTVS with Rami Sayar](http://www.sitepoint.com/build-node-js-powered-chatroom-web-app-getting-started/)
* [FAQ](FAQ)
* [Troubleshooting](Troubleshooting)

See **"Features in-Depth"** below for more information on TypeScript support, running Grunt on build, deploying to Azure, and other NTVS features.

# Contributing
* [Contributing to NTVS](Contributing)
* [Build Instructions for NTVS](Build-Instructions)
* [Running Our Tests](Running-Our-Tests)
* [Manual Test Matrix](Manual-Test-Matrix)
* [Microsoft Internal Contributor Docs](Microsoft-Internal-Contributor-Docs)

# Features In-Depth
* **[IntelliSense and Editing](IntelliSense-and-Editing)**
* **[Debugging](Debugging)**
  * [Basic Debugging](Debugging#basic-debugging)
    * [Breakpoints, call stacks, understanding your application state, and more](Debugging#basic-debugging)
    * [Edit-and-Continue](Debugging#edit-and-continue)
    * [Debugging Options](Debugging#debugging-options)
  * [Advanced Debugging](Advanced-Debugging)
    * [Advanced Breakpoints](Advanced-Debugging#advanced-breakpoints)
    * [Remote Debugging (Windows, Linux, MacOS)](Advanced-Debugging#remote-debugging-windows-linux-macos)
    * [Remote Debugging on Windows Azure](Advanced-Debugging#remote-debugging-on-windows-azure)
    * [Remote Debugging Linux Walkthrough](Remote-Debugging-Node.js-running-on-Linux)
* **[Projects](Projects)**
  * [Project System Overview](Projects#project-system-overview)
  * [Project Types](Projects#project-types)
  * [Import/Create Project from Existing files](Projects#create-project-from-existing-files)
  * [Ignoring Directories for Analysis](Projects#ignoring-directories-for-analysis)
  * [Linked files](Projects#linked-files)
  * [Working with Browser/Client-side code](Working-with-Browser-(Clientside)-JavaScript-in-NTVS)
    * [IntelliSense and Editing](Working-with-Browser-(Clientside)-JavaScript-in-NTVS#intellisense-and-editing)
    * [Debugging](Working-with-Browser-(Clientside)-JavaScript-in-NTVS#debugging)
  * [io.js and ES6 Support](io.js-and-ES6-support)
* **[TypeScript](TypeScript)**
  * [Installation](TypeScript#typescript-installation)
  * [Working with TypeScript](TypeScript#using-typescript)
* **[npm Integration](npm-Integration)**
  * [```npm``` in the Command Prompt](npm-integration#npm-in-the-command-prompt)
  * [```.npm``` in the Node.js Interactive Window](npm-Integration#npm-in-the-nodejs-interactive-window)
  * [npm install GUI](npm-Integration#browsinginstalling-new-npm-packages-in-the-gui)
  * [Solution Explorer](npm-Integration#managing-installed-packages-in-solution-explorer)
  * [npm log in Output Window](npm-Integration#npm-log-in-output-window)
* **[Interactive Window (REPL)](Interactive-Window-(REPL))**
  * [Getting started and opening the Interactive Window](Interactive-Window-(REPL))
  * [Editing and navigation](Interactive-Window-(REPL)#editing)
  * [Commands](Interactive-Window-(REPL)#commands)
  * [Known issues](Interactive-Window-(REPL)#known-issues)
* **[Profiling](Profiling)**
  * [Start a new profiling session](Profiling#start-your-profiling-session)
  * [Using an existing v8 log](Profiling#using-an-existing-v8-log)
* **[Azure Deployment](Azure-Deployment)**
  * [Azure Website using Web Deploy](Publish-to-Azure-Website-using-Web-Deploy)
    * [Deploying your app with the 'Publish' command](Publish-to-Azure-Website-using-Web-Deploy#using-the-publish-command-to-deploy-your-app)
    * [Converting to an Azure project type](Publish-to-Azure-Website-using-Web-Deploy#converting-to-an-azure-project-type)
    * [File Watching](Publish-to-Azure-Website-using-Web-Deploy#file-watching)
    * [Known Issues](Publish-to-Azure-Website-using-Web-Deploy#known-issues)
  * [Azure Website using Git Deploy](Publish-to-Azure-Website-using-Git)
  * [Azure Cloud Service - Web Role and Worker Role](Azure-Cloud-Service-Projects)
    * [Cloud Service overview and requirements](Azure-Cloud-Service-Projects#microsoft-azure-cloud-service-projects)
    * [Creating a Cloud Service project](Azure-Cloud-Service-Projects#microsoft-azure-cloud-service-projects)
    * [Deploying your project](Azure-Cloud-Service-Projects#deploy)
* **[Test Explorer](Test-Explorer)**
  * [Discovering Tests](Test-Explorer#discovering-tests)
    * [Mocha tests](Test-Explorer#discovering-mocha-tests)
    * [Exported tests](Test-Explorer#discovering-exported-tests)
    * [Groups and filters](Test-Explorer#test-explorer-groupsfilters)
  * [Running Tests](Test-Explorer#running-tests)
  * [Extensibility](Test-Framework-Extensibility)
* **[Pre and Post Build Actions (running grunt on build)](Pre-and-Post-Build-Actions)**

# Recommended Extensions
* [Package IntelliSense](https://visualstudiogallery.msdn.microsoft.com/65748cdb-4087-497e-a394-2e3449c8e61e)
* [Web Essentials](http://vswebessentials.com/) (includes jslint and jshint support)
* [Task Runner Explorer](https://visualstudiogallery.msdn.microsoft.com/8e1b4368-4afb-467a-bc13-9650572db708) (for grunt and gulp)
* [EditorConfig](https://visualstudiogallery.msdn.microsoft.com/c8bccfe2-650c-4b42-bc5c-845e21f96328)
* [Minimal Visual Studio settings](https://github.com/mousetraps/minimal-vs-settings) - a set of extensions and settings to make VS feel more minimal.
* [Npm Task Runner](https://visualstudiogallery.msdn.microsoft.com/8f2f2cbc-4da5-43ba-9de2-c9d08ade4941) - Task runner for npm scripts.

# Node.js on Windows Resources
  * [Microsoft Node.js guidelines](https://github.com/Microsoft/nodejs-guidelines)
  * [MAX_PATH workarounds](https://github.com/Microsoft/nodejstools/issues/69)
  * [iisnode](https://github.com/tjanczuk/iisnode/wiki) - hosting Node.js applications on Windows
  * [nvm-windows](https://github.com/coreybutler/nvm-windows) - for switching between Node versions on the fly