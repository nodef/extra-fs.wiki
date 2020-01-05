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
