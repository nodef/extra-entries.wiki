Removes first n entries.
[:package:](https://www.npmjs.com/package/@extra-entries/drop)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/drop)
[:vhs:](https://asciinema.org/a/340348)
[:moon:](https://www.npmjs.com/package/@extra-entries/drop.min)
[:scroll:](https://unpkg.com/@extra-entries/drop/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

> Similar: [take], [drop].

<br>

```javascript
entries.drop(x, [n]);
// x: entries
// n: number of entries (1)
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 2], ["c", 3], ["d", 4], ["e", 5]];
[...entries.drop(x, 2)];
// [ [ "c", 3 ], [ "d", 4 ], [ "e", 5 ] ]

[...entries.drop(x, 3)];
// [ [ "d", 4 ], [ "e", 5 ] ]
```

<br>
<br>


## References

- [Data.List.drop: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:drop)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
- [_.drop: lodash](https://lodash.com/docs/4.17.15#drop)

[drop]: https://github.com/nodef/extra-entries/wiki/drop
[take]: https://github.com/nodef/extra-entries/wiki/take
