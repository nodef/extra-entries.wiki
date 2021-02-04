Picks an arbitrary entry.
[:package:](https://www.npmjs.com/package/@extra-entries/entry)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/entry)
[:vhs:](https://asciinema.org/a/340350)
[:moon:](https://www.npmjs.com/package/@extra-entries/entry.min)
[:scroll:](https://unpkg.com/@extra-entries/entry/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

> Similar: [entry], [isEntry].

<br>

```javascript
entries.entry(x, [r]);
// x: entries
// r: random seed 0->1
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 2], ["c", 3]];
entries.entry(x);
// [ "c", 3 ]

entries.entry(x, 0.5);
// [ "b", 2 ]
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)

[entry]: https://github.com/nodef/extra-entries/wiki/entry
[isEntry]: https://github.com/nodef/extra-entries/wiki/isEntry
