Picks an arbitrary key.
[:package:](https://www.npmjs.com/package/@extra-entries/key)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/key)
[:vhs:](https://asciinema.org/a/340375)
[:moon:](https://www.npmjs.com/package/@extra-entries/key.min)
[:scroll:](https://unpkg.com/@extra-entries/key/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

> Similar: [key], [keys], [isKey].

<br>

```javascript
entries.key(x, [r]);
// x: entries
// r: random seed 0->1
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 2], ["c", 3]];
entries.key(x);
// "c"

entries.key(x, 0.5);
// "b"
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)

[key]: https://github.com/nodef/extra-entries/wiki/key
[keys]: https://github.com/nodef/extra-entries/wiki/keys
[isKey]: https://github.com/nodef/extra-entries/wiki/isKey
