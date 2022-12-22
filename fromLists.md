Convert lists to entries.

<br>

```javascript
function fromLists(x)
// x: lists, i.e. [keys, values]
```

```javascript
const entries = require('extra-entries');

var x = [["a", "b", "c"], [1, 2, 3]];
[...entries.fromLists(x)];
// → [ [ "a", 1 ], [ "b", 2 ], [ "c", 3 ] ]
```

<br>
<br>


## References

- [Array.prototype.entries: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries)
