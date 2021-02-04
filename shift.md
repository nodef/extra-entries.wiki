Removes first entry.
[:package:](https://www.npmjs.com/package/@extra-entries/shift)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/shift)
[:vhs:](https://asciinema.org/a/340395)
[:moon:](https://www.npmjs.com/package/@extra-entries/shift.min)
[:scroll:](https://unpkg.com/@extra-entries/shift/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

<br>

```javascript
entries.shift(x);
// x: entries
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 2], ["c", 3]];
[...entries.shift(x)];
// [ [ "b", 2 ], [ "c", 3 ] ]

var x = [["a", 1], ["b", 2], ["c", 3], ["d", 4]];
[...entries.shift(x)];
// [ [ "b", 2 ], [ "c", 3 ], [ "d", 4 ] ]
```

<br>
<br>


## References

- [Array.prototype.shift: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/shift)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)
