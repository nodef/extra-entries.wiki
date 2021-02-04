Gets value at path in nested entries. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [get], [getAll], [getPath].<br>
> Similar: [hasPath], [getPath].<br>
> Similar: [get], [set], [remove].

<br>

```javascript
entries.getPath(x, p);
// x: nested entries
// p: path
```

```javascript
const entries = require("extra-entries");

var x = [["a", 2], ["b", 4], ["c", 6]];
var y = [["x", x], ["e", 10], ["f", 12]];
entries.getPath(y, ["e"]);
// 10

entries.getPath(y, ["x", "b"]);
// 4

entries.getPath(y, ["x", "b", "c"]);
// undefined
```

<br>
<br>


## References

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)

[get]: https://github.com/nodef/extra-entries/wiki/get
[getAll]: https://github.com/nodef/extra-entries/wiki/getAll
[getPath]: https://github.com/nodef/extra-entries/wiki/getPath
[hasPath]: https://github.com/nodef/extra-entries/wiki/hasPath
[set]: https://github.com/nodef/extra-entries/wiki/set
[remove]: https://github.com/nodef/extra-entries/wiki/remove
[:running:]: https://npm.runkit.com/@extra-entries/get-path
[:vhs:]: https://asciinema.org/a/343724
[:package:]: https://www.npmjs.com/package/@extra-entries/get-path
[:moon:]: https://www.npmjs.com/package/@extra-entries/get-path.min
[:ledger:]: https://unpkg.com/@extra-entries/get-path/
