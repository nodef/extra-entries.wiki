Check if two entries are equal.

> Similar: [compare], [isEqual].

<br>

```javascript
function isEqual(x, y, fc, fm)
// x:  entries
// y:  another entries
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const entries = require('extra-entries');

var x = [["a", 1], ["b", 2]];
var y = [["a", 1], ["b", 2]];
entries.isEqual(x, y);
// → true

var y = [["a", 11], ["b", 12]];
entries.isEqual(x, y);
// → false

entries.isEqual(x, y, (a, b) => (a % 10) - (b % 10));
// → true

entries.isEqual(x, y, null, v => v % 10);
// → true
```

<br>
<br>


## References

- [Array.isEqual: sugarjs](https://sugarjs.com/docs/#/Array/isEqual)
- [is-arrays-equal: @teaegg](https://www.npmjs.com/package/is-arrays-equal)
- [shallow-equal: @moroshko](https://www.npmjs.com/package/shallow-equal)


[compare]: https://github.com/nodef/extra-entries/wiki/compare
[isEqual]: https://github.com/nodef/extra-entries/wiki/isEqual
