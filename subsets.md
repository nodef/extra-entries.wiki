Lists all possible subsets.
[:package:](https://www.npmjs.com/package/@extra-entries/subsets)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/subsets)
[:vhs:](https://asciinema.org/a/341129)
[:moon:](https://www.npmjs.com/package/@extra-entries/subsets.min)
[:scroll:](https://unpkg.com/@extra-entries/subsets/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

> Similar: [subset], [subsets], [isSubset].

<br>

```javascript
entries.subsets(x, [n]);
// x: a map
// n: number of entries (-1 => any)
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 2]];
[...entries.subsets(x)].map(a => [...a]);
// [ [], [ [ "a", 1 ] ], [ [ "b", 2 ] ], [ [ "a", 1 ], [ "b", 2 ] ] ]

var x = [["a", 1], ["b", 2], ["c", 3]];
[...entries.subsets(x)].map(a => [...a]);
// [
//   [],
//   [ [ "a", 1 ] ],
//   [ [ "b", 2 ] ],
//   [ [ "a", 1 ], [ "b", 2 ] ],
//   [ [ "c", 3 ] ],
//   [ [ "a", 1 ], [ "c", 3 ] ],
//   [ [ "b", 2 ], [ "c", 3 ] ],
//   [ [ "a", 1 ], [ "b", 2 ], [ "c", 3 ] ]
// ]
```

<br>
<br>


## References

- [Data.List.subsequences: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:subsequences)

[subset]: https://github.com/nodef/extra-entries/wiki/subset
[subsets]: https://github.com/nodef/extra-entries/wiki/subsets
[isSubset]: https://github.com/nodef/extra-entries/wiki/isSubset
