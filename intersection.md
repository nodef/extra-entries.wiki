Gives entries present in both entries.
[:package:](https://www.npmjs.com/package/@extra-entries/intersection)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/intersection)
[:vhs:](https://asciinema.org/a/340364)
[:moon:](https://www.npmjs.com/package/@extra-entries/intersection.min)
[:scroll:](https://unpkg.com/@extra-entries/intersection/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

> Similar: [union], [intersection], [difference], [symmetricDifference], [isDisjoint].

<br>

```javascript
entries.intersection(x, y, [fc]);
// x:  entries
// y:  another entries
// fc: combine function (a, b)
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 2], ["c", 3], ["d", 4]];
var y = [["b", 20], ["c", 30], ["e", 50]];
[...entries.intersection(x, y)];
// [ [ "b", 2 ], [ "c", 3 ] ]

[...entries.intersection(x, y, (a, b) => b)];
// [ [ "b", 20 ], [ "c", 30 ] ]
```

<br>
<br>


## References

- [Data.Set.intersection: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:intersection)
- [Set.intersection: Python](https://www.programiz.com/python-programming/methods/set/intersection)
- [_.intersection: lodash](https://lodash.com/docs/4.17.15#intersection)
- [_.intersectionBy: lodash](https://lodash.com/docs/4.17.15#intersectionBy)
- [_.intersectionWith: lodash](https://lodash.com/docs/4.17.15#intersectionWith)
- [Array.intersect: sugarjs](https://sugarjs.com/docs/#/Array/intersect)

[intersection]: https://github.com/nodef/extra-entries/wiki/intersection
[union]: https://github.com/nodef/extra-entries/wiki/union
[difference]: https://github.com/nodef/extra-entries/wiki/difference
[symmetricDifference]: https://github.com/nodef/extra-entries/wiki/symmetricDifference
[isDisjoint]: https://github.com/nodef/extra-entries/wiki/isDisjoint
