Removes extra outer directories, say after extracting zip (asynchronous).

```javascript
const fs = require('extra-fs');

// BEFORE:
// /home/user/app
//   - app-master
//     - package.json
//     - README.md

await fs.dehuskDir('/home/user/app');
'/home/user/app/app-master'

// AFTER:
// /home/user/app
//   - package.json
//   - README.md
```
<br>
<br>

## reference

```javascript
fs.dehuskDir(directory, [depth=-1]);

// directory: outermost directory
directory = '/home/user/app'; // string

// depth: maximum number of extra directories to remove
depth = -1; // number (-1 indicates unlimited)

// return -> Promise<string> seed directory
'/home/user/app/app-master'
```
