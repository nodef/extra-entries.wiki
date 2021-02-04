Gives an arbitrary subset. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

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
[:running:]: https://npm.runkit.com/@extra-entries/subset
[:vhs:]: https://asciinema.org/a/341128
[:package:]: https://www.npmjs.com/package/@extra-entries/subset
[:moon:]: https://www.npmjs.com/package/@extra-entries/subset.min
[:ledger:]: https://unpkg.com/@extra-entries/subset/
