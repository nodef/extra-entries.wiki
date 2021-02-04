Gets value at path in nested entries.
[:package:](https://www.npmjs.com/package/@extra-entries/get-path)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/get-path)
[:vhs:](https://asciinema.org/a/343724)
[:moon:](https://www.npmjs.com/package/@extra-entries/get-path.min)
[:scroll:](https://unpkg.com/@extra-entries/get-path/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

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
