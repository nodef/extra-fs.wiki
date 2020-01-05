Locates executable path of programs (asynchronous).

```javascript
const fs = require('extra-fs');


/**
 * Locates executable path of programs (asynchronous).
 * @param {string|RegExp|function} prog program name to look for
 * @param {object?} opt options {cwd, paths, platform}
 * @param {function?} fn callback (err, ans)
 * @returns {Promise<Map>} map of {program -> executable path}
 */
fs.which(program, [options], [callback]);
```
