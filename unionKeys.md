Gives keys present in any entries.
[:package:](https://www.npmjs.com/package/@extra-entries/union-keys)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/union-keys)
[:vhs:](https://asciinema.org/a/340405)
[:moon:](https://www.npmjs.com/package/@extra-entries/union-keys.min)
[:scroll:](https://unpkg.com/@extra-entries/union-keys/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

> Similar: [unionKeys], [intersectionKeys].

<br>

```javascript
entries.unionKeys(...xs);
// xs: n entries
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 2], ["c", 3], ["d", 4]];
var y = [["b", 20], ["c", 30], ["e", 50]];
entries.unionKeys(x, y);
// Set(5) { "a", "b", "c", "d", "e" }
```

<br>
<br>


## References

- [Data.Set.union: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:union)
- [Set.union: Python](https://www.programiz.com/python-programming/methods/set/union)
- [_.union: lodash](https://lodash.com/docs/4.17.15#union)
- [_.unionBy: lodash](https://lodash.com/docs/4.17.15#unionBy)
- [_.unionWith: lodash](https://lodash.com/docs/4.17.15#unionWith)
- [Array.union: sugarjs](https://sugarjs.com/docs/#/Array/union)

[unionKeys]: https://github.com/nodef/extra-entries/wiki/unionKeys
[intersectionKeys]: https://github.com/nodef/extra-entries/wiki/intersectionKeys
