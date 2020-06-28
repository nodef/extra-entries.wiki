Checks if entries has a subset. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [has], [hasValue], [hasEntry], [hasSubset].<br>
> Similar: [subset], [subsets], [hasSubset].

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

