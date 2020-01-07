Locates executable path of programs (asynchronous).

```javascript
const fs = require('extra-fs');

await fs.which('node');
// Map { 'node' => 'C:\\Program Files\\nodejs\\node.exe' }

await fs.which(/node/);
// Map {
//   'node' => 'C:\\Program Files\\nodejs\\node.exe',
//   'nodevars' => 'C:\\Program Files\\nodejs\\nodevars.bat'
// }

fs.which(name => name.startsWith('node'), {
  cwd: process.cwd()
}, (err, ans) => console.log(ans));
// Map {
//   'node' => 'C:\\Program Files\\nodejs\\node.exe',
//   'nodevars' => 'C:\\Program Files\\nodejs\\nodevars.bat'
// }
```
<br>
<br>

## reference

```javascript
fs.which(program, [options], [callback]);

// program: program name to look for
program = 'node';                // string
program = /^node$/;              // RegExp
program = name => name==='node'; // function

// options: options (object)
opt.cwd      = process.cwd();                  // current working directory
opt.paths    = process.env['PATH'].split(';'); // paths to look for executable
opt.platform = os.platform();                  // current platform
// NOTE: setting opt.paths ignores opt.cwd

// callback: callback function
callback = (err, ans) => console.log(ans); // callback mode

// return -> Promise<Map> {program => executable path}
Map { 'node' => 'C:\\Program Files\\nodejs\\node.exe' }
// Promise is always returned whether or not callback is provided.
```
<br>
<br>

## references

- [which command in Linux with examples](https://www.geeksforgeeks.org/which-command-in-linux-with-examples/)
- [What's the relative order with which Windows search for executable files in PATH?](https://stackoverflow.com/questions/1653472/whats-the-relative-order-with-which-windows-search-for-executable-files-in-path)
- [How do you document JSDoc with mixed parameter type?](https://stackoverflow.com/questions/16771258/how-do-you-document-jsdoc-with-mixed-parameter-type)
- [JSDoc: How do I document the “options” object literal for a parent “class”?](https://stackoverflow.com/questions/10683430/jsdoc-how-do-i-document-the-options-object-literal-for-a-parent-class)
- [which - npm](https://www.npmjs.com/package/which)
- [File System | Node.js v13.5.0 Documentation](https://nodejs.org/api/fs.html#fs_fs_readdir_path_options_callback)