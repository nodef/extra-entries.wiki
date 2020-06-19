Checks if entries has a subset. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [subset], [subsets], [isSubset].

```javascript
entries.isSubset(x, y, [fc], [fm]);
// x:  entries
// y:  subset?
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', 3], ['d', 4]];
var y = [['b', 2], ['d', 4]];
entries.isSubset(x, y);
// true

var y = [['b', -2], ['d', -4]];
entries.isSubset(x, y);
// false

entries.isSubset(x, y, (a, b) => Math.abs(a) - Math.abs(b));
// true

entries.isSubset(x, y, null, v => Math.abs(v));
// true
```

### references

- [Data.List.isSubsequenceOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSubsequenceOf)
- [List-Extra.isSubsequenceOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSubsequenceOf)

[subset]: https://github.com/nodef/extra-entries/wiki/subset
[subsets]: https://github.com/nodef/extra-entries/wiki/subsets
[isSubset]: https://github.com/nodef/extra-entries/wiki/isSubset
[:running:]: https://npm.runkit.com/@extra-entries/is-subset
[:vhs:]: https://asciinema.org/a/341126
[:package:]: https://www.npmjs.com/package/@extra-entries/is-subset
[:moon:]: https://www.npmjs.com/package/@extra-entries/is-subset.min
[:ledger:]: https://unpkg.com/@extra-entries/is-subset/
