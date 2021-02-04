Picks an arbitrary value.
[:package:](https://www.npmjs.com/package/@extra-entries/value)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/value)
[:vhs:](https://asciinema.org/a/340406)
[:moon:](https://www.npmjs.com/package/@extra-entries/value.min)
[:scroll:](https://unpkg.com/@extra-entries/value/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

> Similar: [value], [values], [isValue].

<br>

```javascript
entries.value(x, [r]);
// x: entries
// r: random seed 0->1
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 2], ["c", 3]];
entries.value(x);
// 3

entries.value(x, 0.5);
// 2
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)

[value]: https://github.com/nodef/extra-entries/wiki/value
[values]: https://github.com/nodef/extra-entries/wiki/values
[isValue]: https://github.com/nodef/extra-entries/wiki/isValue
