# FAQ

<dl>
  <dt>Why am I getting errors when running my node project in VS that do not occur when running from the command line?</dt>
  <dd>It is possible that nodejstools is using a different copy/version of node.js to the command line. Check the project properties "node.exe path" and modify if necessary. For example nodejstools may default to "C:\Program Files (x86)\nodejs\node.exe" when you have installed a 64 bit version in "C:\Program Files\nodejs\node.exe".</dd>

  <dt>How does Nodejstools depend on Nodejs and npm versions?</dt>
  <dd>
<ul>
<li>The path to the node used at run-time is specified in the project preferences (right click project in solution explorer).</li>
<li>For basic editing and intellisense node and npm do not need to be installed at all.</li>
<li>You will be warned if you use a feature requiring either and they cannot be found (they are searched for in project settings and then the environment).</li>
<li>Some extensions like <a href="https://github.com/madskristensen/WebAnalyzer">Web Analyzer(</a>) and options like the npm integration currently use Visual Studio private versions of Node and npm which are fixed (you might be able to drop in a newer version).</li>
<li>The intellisense is for ES5 but you can switch on experimental ES6 support if you use the <a href="https://nodejs.org/en/docs/es6/">ES6 features available in  node(</a>.</li>
<li>The latest versions of node have been tested for breaking changes as described in the <a href="https://github.com/Microsoft/nodejstools/wiki/Manual-Test-Matrix">manual test matrix</a>. </li></ul>
</dd>

  <dt>Why are the my editor settings such as use spaces for tabs not being followed?</dt>
  <dd>nodejs has it's own setting in the editor language options and does not use the javascript settings. Settings defined with the <a href="https://visualstudiogallery.msdn.microsoft.com/c8bccfe2-650c-4b42-bc5c-845e21f96328">EditorConfig extension</a> will be applied.</dd>

  <dt>Can I use multiple versions of node and switch between them?</dt>
  <dd>Yes. Use a node version manager such as <a href="https://github.com/coreybutler/nvm-windows">nvm-windows</a>. You can also specify the node location in the project settings.</dd>

  <dt>What dependencies does using nodejstools introduce to my code?</dt>
  <dd>Almost none. Apart from the usual Visual Studio solution and project files, which you'll probably want to add to version control, other files are generated when required. In fact, the <em>import existing code</em> option means the solution and project files can also be generated on demand. Thus, VisualStudio + nodejstool can simply use your existing files and command line workflow. Alternatively, various to VisualStudio extensions can be used to add workflow functionality such as linting.</dd>

  <dt>What `.gitignore` file should I use?</dt>
  <dd>You can use this <a href="https://github.com/github/gitignore/blob/master/VisualStudio.gitignore">VisualStudio</a> file that will cause git to ignore `node_modules` and nodejstools temporary files. You might also like to include this <a href="https://github.com/github/gitignore/blob/master/Node.gitignore">node.js</a> file as well.
</dl>


