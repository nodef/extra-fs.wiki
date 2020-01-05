Removes extra outer directories, say after extracting zip (synchronous).

```javascript
const fs = require('extra-fs');

// BEFORE:
// /home/user/app
//   - app-master
//     - package.json
//     - README.md

fs.dehuskDirSync('/home/user/app');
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
fs.dehuskDirSync(directory, [depth=-1]);

// directory: outermost directory
directory = '/home/user/app'; // string

// depth: maximum number of extra directories to remove
depth = -1; // number (-1 indicates unlimited)

// return -> <string> seed directory
'/home/user/app/app-master'
```
