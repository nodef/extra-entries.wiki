Gets entries without the first entry.
[:package:](https://www.npmjs.com/package/@extra-entries/tail)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/tail)
[:vhs:](https://asciinema.org/a/340402)
[:moon:](https://www.npmjs.com/package/@extra-entries/tail.min)
[:scroll:](https://unpkg.com/@extra-entries/tail/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

> Similar: [head], [tail].

<br>

```javascript
entries.tail(x);
// x: entries
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 2], ["c", 3]];
[...entries.tail(x)];
// [ [ "b", 2 ], [ "c", 3 ] ]

var x = [["a", 1]];
[...entries.tail(x)];
// []
```

<br>
<br>


## References

- [Data.List.tail: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:tail)
- [_.tail: lodash](https://lodash.com/docs/4.17.15#tail)

[head]: https://github.com/nodef/extra-entries/wiki/head
[tail]: https://github.com/nodef/extra-entries/wiki/tail
