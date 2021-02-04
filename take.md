Keeps first n entries only.
[:package:](https://www.npmjs.com/package/@extra-entries/take)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/take)
[:vhs:](https://asciinema.org/a/340403)
[:moon:](https://www.npmjs.com/package/@extra-entries/take.min)
[:scroll:](https://unpkg.com/@extra-entries/take/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

> Similar: [take], [drop].

<br>

```javascript
entries.take(x, [n]);
// x: entries
// n: number of entries (1)
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 2], ["c", 3], ["d", 4]];
[...entries.take(x, 2)];
// [ [ "a", 1 ], [ "b", 2 ] ]

[...entries.take(x, 3)];
// [ [ "a", 1 ], [ "b", 2 ], [ "c", 3 ] ]
```

<br>
<br>


## References

- [Data.List.take: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:take)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
- [_.take: lodash](https://lodash.com/docs/4.17.15#take)
- [Array.to: sugarjs](https://sugarjs.com/docs/#/Array/to)

[take]: https://github.com/nodef/extra-entries/wiki/take
[drop]: https://github.com/nodef/extra-entries/wiki/drop
