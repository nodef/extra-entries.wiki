List all keys.

> Similar: [randomKey], [keys], [has].

<br>

```javascript
function keys(x)
// x: entries
```

```javascript
const entries = require('extra-entries');

var x = [["a", 1], ["b", 2], ["c", 3]];
[...entries.keys(x)];
// → [ "a", "b", "c" ]
```

<br>
<br>


## References

- [Array.prototype.values: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/values)


[randomKey]: https://github.com/nodef/extra-entries/wiki/randomKey
[keys]: https://github.com/nodef/extra-entries/wiki/keys
[has]: https://github.com/nodef/extra-entries/wiki/has
