Gives an arbitrary subset.
[:package:](https://www.npmjs.com/package/@extra-entries/subset)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/subset)
[:vhs:](https://asciinema.org/a/341128)
[:moon:](https://www.npmjs.com/package/@extra-entries/subset.min)
[:scroll:](https://unpkg.com/@extra-entries/subset/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

> Similar: [subset], [subsets], [isSubset].

<br>

```javascript
entries.subset(x, [n], [r]);
// x: entries
// n: number of entries (-1 => any)
// r: random seed 0->1
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 2], ["c", 3], ["d", 4]];
[...entries.subset(x)];
// [ [ "a", 1 ], [ "d", 4 ] ]

[...entries.subset(x, 3, 0.3)];
// [ [ "a", 1 ], [ "b", 2 ], [ "d", 4 ] ]

[...entries.subset(x, 2, 0.3)];
// [ [ "b", 2 ], [ "d", 4 ] ]
```

<br>
<br>


## References

- [shuffle: PHP](https://www.php.net/manual/en/function.shuffle.php)
- [shuffle-seed: @webcaetano](https://www.npmjs.com/package/shuffle-seed)
- [shuffle-array: @pazguille](https://www.npmjs.com/package/shuffle-array)
- [Seeding the random number generator in Javascript](https://stackoverflow.com/a/47593316/1413259)

[subset]: https://github.com/nodef/extra-entries/wiki/subset
[subsets]: https://github.com/nodef/extra-entries/wiki/subsets
[isSubset]: https://github.com/nodef/extra-entries/wiki/isSubset
