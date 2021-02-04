Deletes an entry.
[:package:](https://www.npmjs.com/package/@extra-entries/remove)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/remove)
[:vhs:](https://asciinema.org/a/340387)
[:moon:](https://www.npmjs.com/package/@extra-entries/remove.min)
[:scroll:](https://unpkg.com/@extra-entries/remove/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

> Similar: [get], [set], [remove].

<br>

```javascript
entries.remove(x, k);
// x: entries
// k: key
```

```javascript
const entries = require("extra-entries");

var x = [["a", 2], ["b", 4], ["c", 6], ["d", 8]];
[...entries.remove(x, "b")];
// [ [ "a", 2 ], [ "c", 6 ], [ "d", 8 ] ]

[...entries.remove(x, "d")];
// [ [ "a", 2 ], [ "b", 4 ], [ "c", 6 ] ]
```

<br>
<br>


## References

- [List-Extra.updateAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#updateAt)
- [List.set: Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#set(int,%20E))

[remove]: https://github.com/nodef/extra-entries/wiki/remove
[get]: https://github.com/nodef/extra-entries/wiki/get
[set]: https://github.com/nodef/extra-entries/wiki/set
