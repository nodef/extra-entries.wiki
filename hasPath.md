Checks if nested entries has a path. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [hasPath], [getPath].

<br>

```javascript
entries.hasPath(x, p);
// x: nested entries
// p: path
```

```javascript
const entries = require("extra-entries");

var x = [["a", 2], ["b", 4], ["c", 6]];
var y = [["x", x], ["e", 10], ["f", 12]];
entries.hasPath(y, ["e"]);
// true

entries.hasPath(y, ["x", "b"]);
// true

entries.hasPath(y, ["x", "b", "c"]);
// false
```

<br>
<br>


## References

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)

[has]: https://github.com/nodef/extra-entries/wiki/has
[hasValue]: https://github.com/nodef/extra-entries/wiki/hasValue
[hasEntry]: https://github.com/nodef/extra-entries/wiki/hasEntry
[hasSubset]: https://github.com/nodef/extra-entries/wiki/hasSubset
[hasPath]: https://github.com/nodef/extra-entries/wiki/hasPath
[getPath]: https://github.com/nodef/extra-entries/wiki/getPath
[:running:]: https://npm.runkit.com/@extra-entries/has-path
[:vhs:]: https://asciinema.org/a/343725
[:package:]: https://www.npmjs.com/package/@extra-entries/has-path
[:moon:]: https://www.npmjs.com/package/@extra-entries/has-path.min
[:ledger:]: https://unpkg.com/@extra-entries/has-path/
