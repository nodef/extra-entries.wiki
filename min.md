Finds smallest entry.
[:package:](https://www.npmjs.com/package/@extra-entries/min)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/min)
[:vhs:](https://asciinema.org/a/340380)
[:moon:](https://www.npmjs.com/package/@extra-entries/min.min)
[:scroll:](https://unpkg.com/@extra-entries/min/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

> Similar: [min], [max], [range].

<br>

```javascript
entries.min(x, [fc], [fm]);
// x:  entries
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 2], ["c", -3], ["d", -4]];
entries.min(x);
// [ "d", -4 ]

entries.min(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ "a", 1 ]

entries.min(x, null, v => Math.abs(v));
// [ "a", 1 ]
```

<br>
<br>


## References

- [Math.min: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/min)
- [Array.min: sugarjs](https://sugarjs.com/docs/#/Array/min)

[min]: https://github.com/nodef/extra-entries/wiki/min
[max]: https://github.com/nodef/extra-entries/wiki/max
[range]: https://github.com/nodef/extra-entries/wiki/range
