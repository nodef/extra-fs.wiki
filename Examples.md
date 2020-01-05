```javascript
// checks if directory is empty
var dir = '/home/user/newdir';
var emptyDir = fs.readdirSync(dir).length===0;
```