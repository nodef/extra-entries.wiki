Checks if entries have no common keys.
[:package:](https://www.npmjs.com/package/@extra-entries/is-disjoint)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/is-disjoint)
[:vhs:](https://asciinema.org/a/340366)
[:moon:](https://www.npmjs.com/package/@extra-entries/is-disjoint.min)
[:scroll:](https://unpkg.com/@extra-entries/is-disjoint/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

<br>

```javascript
entries.isDisjoint(x, y);
// x: entries
// y: another entries
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 2], ["c", 3]];
var y = [["c", 3], ["d", 4]];
entries.isDisjoint(x, y);
// false

var y = [["d", 4]];
entries.isDisjoint(x, y);
// true
```

<br>
<br>


## References

- [Data.Set.disjoint: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:disjoint)
- [Set.isdisjoint: Python](https://www.programiz.com/python-programming/methods/set/isdisjoint)

[union]: https://github.com/nodef/extra-entries/wiki/union
[intersection]: https://github.com/nodef/extra-entries/wiki/intersection
[difference]: https://github.com/nodef/extra-entries/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-entries/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-entries/wiki/isDisjoint
