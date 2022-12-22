Find largest entry.

> Similar: [max], [maxEntry].<br>
> Similar: [min], [max], [range].

<br>

```javascript
function maxEntry(x, fc, fm)
// x:  entries
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const entries = require('extra-entries');

var x = [["a", 1], ["b", 2], ["c", -3], ["d", -4]];
entries.maxEntry(x);
// → [ "b", 2 ]

entries.maxEntry(x, (a, b) => Math.abs(a) - Math.abs(b));
// → [ "d", -4 ]

entries.maxEntry(x, null, v => Math.abs(v));
// → [ "d", -4 ]
```

<br>
<br>


## References

- [Math.max: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)
- [Array.max: sugarjs](https://sugarjs.com/docs/#/Array/max)


[min]: https://github.com/nodef/extra-entries/wiki/min
[max]: https://github.com/nodef/extra-entries/wiki/max
[range]: https://github.com/nodef/extra-entries/wiki/range
[maxEntry]: https://github.com/nodef/extra-entries/wiki/maxEntry
