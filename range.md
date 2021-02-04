Finds smallest and largest entries.
[:package:](https://www.npmjs.com/package/@extra-entries/range)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/range)
[:vhs:](https://asciinema.org/a/340383)
[:moon:](https://www.npmjs.com/package/@extra-entries/range.min)
[:scroll:](https://unpkg.com/@extra-entries/range/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

> Similar: [min], [max], [range].

<br>

```javascript
entries.range(x, [fc], [fm]);
// x:  entries
// fc: compare function (a, b)
// fm: map function (v, k, x)
// → [smallest, largest]
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 2], ["c", -3], ["d", -4]];
entries.range(x);
// [ [ "d", -4 ], [ "b", 2 ] ]

entries.range(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ [ "a", 1 ], [ "d", -4 ] ]

entries.range(x, null, v => Math.abs(v));
// [ [ "a", 1 ], [ "d", -4 ] ]
```

<br>
<br>


## References

- [range: MATLAB](https://www.mathworks.com/help/stats/range.html)

[min]: https://github.com/nodef/extra-entries/wiki/min
[max]: https://github.com/nodef/extra-entries/wiki/max
[range]: https://github.com/nodef/extra-entries/wiki/range
