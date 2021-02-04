Combines matching entries from all entries.
[:package:](https://www.npmjs.com/package/@extra-entries/zip)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/zip)
[:vhs:](https://asciinema.org/a/340724)
[:moon:](https://www.npmjs.com/package/@extra-entries/zip.min)
[:scroll:](https://unpkg.com/@extra-entries/zip/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

> Similar: [cartesianProduct], [zip].

<br>

```javascript
entries.zip(xs, [fm], [ft], [vd]);
// xs: n entries
// fm: map function (vs, k)
// ft: till function (dones) (some)
// vd: default value
```

```javascript
const entries = require("extra-entries");
const array = require("extra-array");

var x = [["a", 1], ["b", 2], ["c", 3]];
var y = [["a", 10], ["b", 20]];
[...entries.zip([x, y])];
// [ [ "a", [ 1, 10 ] ], [ "b", [ 2, 20 ] ] ] (shortest)

[...entries.zip([x, y], ([a, b]) => a + b)];
// [ [ "a", 11 ], [ "b", 22 ] ]

[...entries.zip([x, y], null, array.some)];
// [ [ "a", [ 1, 10 ] ], [ "b", [ 2, 20 ] ] ] (shortest)

[...entries.zip([x, y], null, array.every, 0)];
// [ [ "a", [ 1, 10 ] ], [ "b", [ 2, 20 ] ], [ "c", [ 3, 0 ] ] ] (longest)
```

<br>
<br>


## References

- [Data.List.zipWith: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:zipWith)
- [List-Extra.zip: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#zip)
- [zip: Python](https://www.programiz.com/python-programming/methods/built-in/zip)
- [itertools.zip_longest: Python](https://docs.python.org/3/library/itertools.html#itertools.zip_longest)
- [zip: Ruby](https://apidock.com/ruby/Array/zip)
- [_.zip: lodash](https://lodash.com/docs/4.17.15#zip)
- [_.zipWith: lodash](https://lodash.com/docs/4.17.15#zipWith)
- [Array.zip: sugarjs](https://sugarjs.com/docs/#/Array/zip)

[cartesianProduct]: https://github.com/nodef/extra-entries/wiki/cartesianProduct
[zip]: https://github.com/nodef/extra-entries/wiki/zip
