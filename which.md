Locates executable path of programs (asynchronous).

```javascript
const fs = require('extra-fs');

await fs.which('node');
// Map { 'node' => 'C:\\Program Files\\nodejs\\node.exe' }

fs.whichSync(/node/);
// Map {
//   'node' => 'C:\\Program Files\\nodejs\\node.exe',
//   'nodevars' => 'C:\\Program Files\\nodejs\\nodevars.bat'
// }

fs.whichSync(name => name.startsWith('node'), {
  cwd: process.cwd(),
  paths: process.env['PATH'].split(';'),
  platform: 'win32'
});
// Map {
//   'node' => 'C:\\Program Files\\nodejs\\node.exe',
//   'nodevars' => 'C:\\Program Files\\nodejs\\nodevars.bat'
// }

// program: program name to look for
/**
 * Locates executable path of programs (asynchronous).
 * @param {string|RegExp|function} prog program name to look for
 * @param {object?} opt options {cwd, paths, platform}
 * @param {function?} fn callback (err, ans)
 * @returns {Promise<Map>} map of {program -> executable path}
 */
```
