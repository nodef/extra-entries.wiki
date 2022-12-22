List all possible subsets.

> Similar: [randomSubset], [subsets], [hasSubset].

<br>

```javascript
function subsets(x, n)
// x: entries
// n: number of entries in each subset [-1 ⇒ any]
```

```javascript
const entries = require('extra-entries');

var x = [["a", 1], ["b", 2]];
[...entries.subsets(x)].map(a => [...a]);
// → [ [], [ [ "a", 1 ] ], [ [ "b", 2 ] ], [ [ "a", 1 ], [ "b", 2 ] ] ]

var x = [["a", 1], ["b", 2], ["c", 3]];
[...entries.subsets(x)].map(a => [...a]);
// → [
// →   [],
// →   [ [ "a", 1 ] ],
// →   [ [ "b", 2 ] ],
// →   [ [ "a", 1 ], [ "b", 2 ] ],
// →   [ [ "c", 3 ] ],
// →   [ [ "a", 1 ], [ "c", 3 ] ],
// →   [ [ "b", 2 ], [ "c", 3 ] ],
// →   [ [ "a", 1 ], [ "b", 2 ], [ "c", 3 ] ]
// → ]
```

<br>
<br>


## References

- [Data.List.subsequences: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:subsequences)


[randomSubset]: https://github.com/nodef/extra-entries/wiki/randomSubset
[subsets]: https://github.com/nodef/extra-entries/wiki/subsets
[hasSubset]: https://github.com/nodef/extra-entries/wiki/hasSubset
