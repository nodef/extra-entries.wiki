Exchanges two values.
[:package:](https://www.npmjs.com/package/@extra-entries/swap)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/swap)
[:vhs:](https://asciinema.org/a/340400)
[:moon:](https://www.npmjs.com/package/@extra-entries/swap.min)
[:scroll:](https://unpkg.com/@extra-entries/swap/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

<br>

```javascript
entries.swap(x, k, l);
// x: entries
// k: a key
// l: another key
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 2], ["c", 3], ["d", 4]];
[...entries.swap(x, "a", "b")];
// [ [ "a", 2 ], [ "b", 1 ], [ "c", 3 ], [ "d", 4 ] ]

[...entries.swap(x, "a", "d")];
// [ [ "a", 4 ], [ "b", 2 ], [ "c", 3 ], [ "d", 1 ] ]
```

<br>
<br>


## References

- [List-Extra.swapAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#swapAt)
- [Collections.swap: Java](https://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#swap(java.util.List,%20int,%20int))
- [pure-swap: @alferov](https://www.npmjs.com/package/pure-swap)
