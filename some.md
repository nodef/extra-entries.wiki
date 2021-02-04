Checks if any value satisfies a test.
[:package:](https://www.npmjs.com/package/@extra-entries/some)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/some)
[:vhs:](https://asciinema.org/a/340397)
[:moon:](https://www.npmjs.com/package/@extra-entries/some.min)
[:scroll:](https://unpkg.com/@extra-entries/some/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

> Similar: [some], [every].

<br>

```javascript
entries.some(x, ft);
// x:  entries
// ft: test function (v, k, x)
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 2], ["c", -3], ["d", -4]];
entries.some(x, v => v > 10);
// false

entries.some(x, v => v < 0);
// true
```

<br>
<br>


## References

- [Array.prototype.some: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/some)
- [any: Python](https://docs.python.org/3/library/functions.html#any)
- [Array.some: sugarjs](https://sugarjs.com/docs/#/Array/some)

[some]: https://github.com/nodef/extra-entries/wiki/some
[every]: https://github.com/nodef/extra-entries/wiki/every
