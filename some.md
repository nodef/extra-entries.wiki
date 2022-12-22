Check if any value satisfies a test.

> Similar: [some], [every].

<br>

```javascript
function some(x, ft)
// x:  entries
// ft: test function (v, k, x)
```

```javascript
const entries = require('extra-entries');

var x = [["a", 1], ["b", 2], ["c", -3], ["d", -4]];
entries.some(x, v => v > 10);
// → false

entries.some(x, v => v < 0);
// → true
```

<br>
<br>


## References

- [Array.prototype.some: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/some)
- [any: Python](https://docs.python.org/3/library/functions.html#any)
- [Array.some: sugarjs](https://sugarjs.com/docs/#/Array/some)


[some]: https://github.com/nodef/extra-entries/wiki/some
[every]: https://github.com/nodef/extra-entries/wiki/every
