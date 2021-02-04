Checks if two maps are equal.
[:package:](https://www.npmjs.com/package/@extra-entries/is-equal)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/is-equal)
[:vhs:](https://asciinema.org/a/340370)
[:moon:](https://www.npmjs.com/package/@extra-entries/is-equal.min)
[:scroll:](https://unpkg.com/@extra-entries/is-equal/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

> Similar: [compare], [isEqual].

<br>

```javascript
entries.isEqual(x, y, [fc], [fm]);
// x:  a map
// y:  another map
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 2]];
var y = [["a", 1], ["b", 2]];
entries.isEqual(x, y);
// true

var y = [["a", 11], ["b", 12]];
entries.isEqual(x, y);
// false

entries.isEqual(x, y, (a, b) => (a % 10) - (b % 10));
// true

entries.isEqual(x, y, null, v => v % 10);
// true
```

<br>
<br>


## References

- [Array.isEqual: sugarjs](https://sugarjs.com/docs/#/Array/isEqual)
- [is-arrays-equal: @teaegg](https://www.npmjs.com/package/is-arrays-equal)
- [shallow-equal: @moroshko](https://www.npmjs.com/package/shallow-equal)

[compare]: https://github.com/nodef/extra-entries/wiki/compare
[isEqual]: https://github.com/nodef/extra-entries/wiki/isEqual
