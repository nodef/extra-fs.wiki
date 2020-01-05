```javascript
var dir = '/home/user/newdir';

// ensure that directory exists
fs.mkdirSync(dir, {recursive: true});

// checks if directory is empty
var emptyDir = fs.readdirSync(dir).length===0;
```