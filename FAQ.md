# FAQ

<dl>
  <dt>How does Nodejstools depend on Nodejs and npm versions?</dt>
  <dd>For basic editing node and npm do not need to be installed. You will be warned if you use a feature requiring either and they cannot be found (they are searched for in project settings and then the environment) Otherwise, intellisense does not depend on node version but only installed modules can be analysed. The latest versions of node have been tested for breaking changes as described in the <a href="https://github.com/Microsoft/nodejstools/wiki/Manual-Test-Matrix">manual test matrix</a>.</dd>

  <dt>Can I use multiple versions of node and switch between them?</dt>
  <dd>Yes. Use a node version manager such as <a href="https://github.com/coreybutler/nvm-windows">nvm-windows</a>. You can also specify the node location in the project settings.</dd>

  <dt>What dependencies does using nodejstools introduce to my code?</dt>
  <dd>Almost none. Apart from the usual Visual Studio solution and project files, which you'll probably want to add to version control, other files are generated when required. In fact, the <em>import existing code</em> option means the solution and project files can also be generated on demand. Otherwise, nodejstool simply uses your existing files and command line tools.</dd>

  <dt>Why are the my editor settings such as use spaces for tabs not being followed?</dt>
  <dd>nodejs has it's own setting in the editor language options and does not use the javascript settings.</dd>

  <dt>What `.gitignore` file should I use?</dt>
  <dd>You can use this <a href="https://github.com/github/gitignore/blob/master/VisualStudio.gitignore">VisualStudio</a> file that will cause git to ignore `node_modules` and nodejstools temporary files. You might also like to include this <a href="https://github.com/github/gitignore/blob/master/Node.gitignore">node.js</a> file as well.
</dl>


