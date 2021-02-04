Checks if entries has a subset. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [subset], [subsets], [hasSubset].

<br>

```javascript
entries.hasSubset(x, y, [fc], [fm]);
// x:  entries
// y:  subset?
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 2], ["c", 3], ["d", 4]];
var y = [["b", 2], ["d", 4]];
entries.hasSubset(x, y);
// true

var y = [["b", -2], ["d", -4]];
entries.hasSubset(x, y);
// false

entries.hasSubset(x, y, (a, b) => Math.abs(a) - Math.abs(b));
// true

entries.hasSubset(x, y, null, v => Math.abs(v));
// true
```

<br>
<br>


## References

- [Data.List.isSubsequenceOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSubsequenceOf)
- [List-Extra.isSubsequenceOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSubsequenceOf)

[has]: https://github.com/nodef/extra-entries/wiki/has
[hasValue]: https://github.com/nodef/extra-entries/wiki/hasValue
[hasEntry]: https://github.com/nodef/extra-entries/wiki/hasEntry
[hasSubset]: https://github.com/nodef/extra-entries/wiki/hasSubset
[subset]: https://github.com/nodef/extra-entries/wiki/subset
[subsets]: https://github.com/nodef/extra-entries/wiki/subsets
[:running:]: https://npm.runkit.com/@extra-entries/has-subset
[:package:]: https://www.npmjs.com/package/@extra-entries/has-subset
[:moon:]: https://www.npmjs.com/package/@extra-entries/has-subset.min
[:ledger:]: https://unpkg.com/@extra-entries/has-subset/
[:vhs:]: https://asciinema.org/a/343721
[hasPath]: https://github.com/nodef/extra-entries/wiki/hasPath
