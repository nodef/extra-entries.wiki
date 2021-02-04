Sets value at key. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [get], [set], [remove].

<br>

```javascript
entries.set(x, k, v);
// x: entries
// k: key
// v: value
```

```javascript
const entries = require("extra-entries");

var x = [["a", 2], ["b", 4], ["c", 6], ["d", 8]];
[...entries.set(x, "b", 40)];
// [ [ "a", 2 ], [ "b", 40 ], [ "c", 6 ], [ "d", 8 ] ]

[...entries.set(x, "d", 80)];
// [ [ "a", 2 ], [ "b", 4 ], [ "c", 6 ], [ "d", 80 ] ]
```

<br>
<br>


## References

- [List-Extra.updateAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#updateAt)
- [List.set: Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#set(int,%20E))

[:running:]: https://npm.runkit.com/@extra-entries/set
[:package:]: https://www.npmjs.com/package/@extra-entries/set
[:moon:]: https://www.npmjs.com/package/@extra-entries/set.min
[:ledger:]: https://unpkg.com/@extra-entries/set/
[set]: https://github.com/nodef/extra-entries/wiki/set
[get]: https://github.com/nodef/extra-entries/wiki/get
[remove]: https://github.com/nodef/extra-entries/wiki/remove
[:vhs:]: https://asciinema.org/a/340394
