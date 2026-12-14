# Node.js Notes

## Node.js and JavaScript Engines

- Node.js - open source, cross platform, runtime environment used to run JavaScript code outside of a browser.
- v8 engine - JavaScript engine used by Node.js and Google Chrome. Converts JavaScript code into machine code.
- Firefox uses SpiderMonkey engine, Safari uses JavaScriptCore engine, Microsoft Edge uses Chakra engine.

## npm and Project Commands

- `npm install` - command to install a package and its dependencies.
- `npm install <package_name>` or `npm i <package_name>` - command to install a specific package and its dependencies.
- `node -v` - check the version of Node.js installed on your system.
- npm - Node Package Manager, a package manager for JavaScript that allows you to install and manage libraries and dependencies for your Node.js projects.
- `npm init` - command to create a new Node.js project and generate a package.json file.
- `npm init -y` - command to create a new Node.js project and generate a package.json file with default values.
- `npm i <package_name> @version` - command to install a specific version of a package and its dependencies.
- `npm uninstall <package_name>` - command to uninstall a package and its dependencies.
- `npm list` - command to list all installed packages and their versions in the current project.
- package.json - a configuration file that contains metadata about a Node.js project, including its name, version, dependencies, and scripts.

## Running Scripts and Importing Modules

- `npm start` - command to start a Node.js application defined in the package.json file.
- `npm run dev` - command to run the development script defined in the package.json file.
- `npm run test` - command to run the test script defined in the package.json file.
- `const varname = require('module_name')` - syntax to import a module in Node.js. The module can be a built-in module, a third-party module, or a custom module created by the user.
- `npm run <script_name>` - command to run a script defined in the package.json file. The script can be a custom script or a built-in script provided by Node.js or npm.

## Node.js Tools

- nvm - Node Version Manager, a tool that allows you to manage multiple versions of Node.js on your system. It allows you to switch between different versions of Node.js and npm easily.
- repl - Read-Evaluate-Print Loop, an interactive shell that allows you to execute JavaScript code in real-time. You can start the REPL by running the command 'node' in your terminal or command prompt.
- repl vs node - repl is an interactive shell that allows you to execute JavaScript code in real-time, while node is a command-line interface that allows you to run JavaScript files and scripts. The REPL is useful for testing and experimenting with code, while node is used for running applications and scripts.

## Global and Process Objects

Node has global and process objects, but it does not have window and document objects like in the browser.

Global object is a built-in object that provides access to global variables and functions in Node.js. It is similar to the window object in the browser. The process object is a built-in object that provides information about the current Node.js process, such as its environment variables, command-line arguments, and exit codes. It is similar to the document object in the browser, but it is not used for manipulating the DOM.

```js
global.name = "Harsh"
function greet() {
    console.log("hello " + global.name)
}
greet()
```

Process object is a built-in object that provides information about the current Node.js process, such as its environment variables, command-line arguments, and exit codes. It is similar to the document object in the browser, but it is not used for manipulating the DOM.

```js
console.log(process.version) // prints the version of Node.js currently running on the system.
console.log(process.platform) // prints the platform on which Node.js is running (e.g., 'win32', 'darwin', 'linux').
console.log(process.arch) // prints the architecture of the system on which Node.js is running (e.g., 'x64', 'arm', 'ia32').
console.log(process.cwd()) // prints the current working directory of the Node.js process.
console.log(process.argv) // IMP - prints an array containing the command-line arguments passed to the Node.js process. The first element is the path to the Node.js executable, and the second element is the path to the JavaScript file being executed. Any additional arguments are included in the array as well.
```

```js
const name = process.argv[2]
console.log('Hello ' + name)
```
