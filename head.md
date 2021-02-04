Gets first entry.
[:package:](https://www.npmjs.com/package/@extra-entries/head)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/head)
[:vhs:](https://asciinema.org/a/340363)
[:moon:](https://www.npmjs.com/package/@extra-entries/head.min)
[:scroll:](https://unpkg.com/@extra-entries/head/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

> Similar: [head], [tail].

<br>

```javascript
entries.head(x, [ed]);
// x:  entries
// ed: default entry
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 2], ["c", 3]];
entries.head(x);
// [ "a", 1 ]

var x = [];
entries.head(x, ["", -1]);
// [ "", -1 ]
```

<br>
<br>


## References

- [Data.List.head: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:head)
- [_.head: lodash](https://lodash.com/docs/4.17.15#head)
- [Array.first: sugarjs](https://sugarjs.com/docs/#/Array/first)

[head]: https://github.com/nodef/extra-entries/wiki/head
[tail]: https://github.com/nodef/extra-entries/wiki/tail
