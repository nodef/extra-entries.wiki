Appends entries from maps, preferring last.
[:package:](https://www.npmjs.com/package/@extra-entries/concat)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/concat)
[:vhs:](https://asciinema.org/a/340344)
[:moon:](https://www.npmjs.com/package/@extra-entries/concat.min)
[:scroll:](https://unpkg.com/@extra-entries/concat/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

<br>

```javascript
entries.concat(...xs);
// xs: n entries
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 2]];
var y = [["c", 3], ["d", 4]];
[...entries.concat(x, y)];
// [ [ "a", 1 ], [ "b", 2 ], [ "c", 3 ], [ "d", 4 ] ]

var z = [["d", 40], ["e", 50]];
[...entries.concat(x, y, z)];
// [ [ "a", 1 ], [ "b", 2 ], [ "c", 3 ], [ "d", 40 ], [ "e", 50 ] ]
```

<br>
<br>


## References

- [Array.prototype.concat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/concat)
- [Array.add: sugarjs](https://sugarjs.com/docs/#/Array/add)
