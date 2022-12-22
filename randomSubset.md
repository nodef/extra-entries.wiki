Pick an arbitrary subset.

> Similar: [randomSubset], [subsets], [hasSubset].

<br>

```javascript
function randomSubset(x, n, fr)
// x:  entries
// n:  number of entries [-1 ⇒ any]
// fr: random number generator ([0, 1))
```

```javascript
const entries = require('extra-entries');

var x = [["a", 1], ["b", 2], ["c", 3], ["d", 4]];
[...entries.randomSubset(x)];
// → [ [ "a", 1 ], [ "d", 4 ] ]

[...entries.randomSubset(x, 3)];
// → [ [ "a", 1 ], [ "b", 2 ], [ "d", 4 ] ]

[...entries.randomSubset(x, 2)];
// → [ [ "b", 2 ], [ "d", 4 ] ]
```

<br>
<br>


## References

- [shuffle: PHP](https://www.php.net/manual/en/function.shuffle.php)
- [shuffle-seed: @webcaetano](https://www.npmjs.com/package/shuffle-seed)
- [shuffle-array: @pazguille](https://www.npmjs.com/package/shuffle-array)
- [Seeding the random number generator in Javascript](https://stackoverflow.com/a/47593316/1413259)


[randomSubset]: https://github.com/nodef/extra-entries/wiki/randomSubset
[subsets]: https://github.com/nodef/extra-entries/wiki/subsets
[hasSubset]: https://github.com/nodef/extra-entries/wiki/hasSubset
