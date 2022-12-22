Find smallest and largest values.

> Similar: [range], [rangeEntries].<br>
> Similar: [min], [max], [range].

<br>

```javascript
function range(x, fc, fm)
// x:  entries
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const entries = require('extra-entries');

var x = [["a", 1], ["b", 2], ["c", -3], ["d", -4]];
entries.range(x);
// → [ -4, 2 ]

entries.range(x, (a, b) => Math.abs(a) - Math.abs(b));
// → [ 1, -4 ]

entries.range(x, null, v => Math.abs(v));
// → [ 1, -4 ]
```

<br>
<br>


## References

- [range: MATLAB](https://www.mathworks.com/help/stats/range.html)


[min]: https://github.com/nodef/extra-entries/wiki/min
[max]: https://github.com/nodef/extra-entries/wiki/max
[range]: https://github.com/nodef/extra-entries/wiki/range
[rangeEntries]: https://github.com/nodef/extra-entries/wiki/rangeEntries
