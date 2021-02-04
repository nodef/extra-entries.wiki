Gives entries present in any entries.
[:package:](https://www.npmjs.com/package/@extra-entries/union)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/union)
[:vhs:](https://asciinema.org/a/340404)
[:moon:](https://www.npmjs.com/package/@extra-entries/union.min)
[:scroll:](https://unpkg.com/@extra-entries/union/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

<br>

```javascript
entries.union(x, y, [fc]);
// x:  entries
// y:  another entries
// fc: combine function (a, b)
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 2], ["c", 3]];
var y = [["b", 20], ["c", 30], ["d", 40]];
[...entries.union(x, y)];
// [ [ "a", 1 ], [ "b", 2 ], [ "c", 3 ], [ "d", 40 ] ]

[...entries.union(x, y, (a, b) => b)];
// [ [ "a", 1 ], [ "b", 20 ], [ "c", 30 ], [ "d", 40 ] ]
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

[union]: https://github.com/nodef/extra-entries/wiki/union
[intersection]: https://github.com/nodef/extra-entries/wiki/intersection
[difference]: https://github.com/nodef/extra-entries/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-entries/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-entries/wiki/isDisjoint
