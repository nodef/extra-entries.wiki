Join entries together into a string.

<br>

```javascript
function join(x, sep, asc)
// x:   entries
// sep: separator [,]
// asc: associator [=]
```

```javascript
const entries = require('extra-entries');

var x = [["a", 1], ["b", 2], ["c", 3]];
entries.join(x);
// → "a=1,b=2,c=3"

entries.join(x, ", ", " => ");
// → "a => 1, b => 2, c => 3"
```

<br>
<br>


## References

- [Array.prototype.join: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join)
