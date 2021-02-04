Lists cartesian product of entries.
[:package:](https://www.npmjs.com/package/@extra-entries/cartesian-product)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/cartesian-product)
[:vhs:](https://asciinema.org/a/340340)
[:moon:](https://www.npmjs.com/package/@extra-entries/cartesian-product.min)
[:scroll:](https://unpkg.com/@extra-entries/cartesian-product/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

> Similar: [cartesianProduct], [zip].

<br>

```javascript
entries.cartesianProduct(xs, fm);
// xs: n entries
// fm: map function (vs, i)
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 2], ["c", 3]];
var y = [["d", 10], ["e", 20]];
[...entries.cartesianProduct([x, y])].map(x => [...x]);
// [
//   [ [ "a", 1 ], [ "d", 10 ] ],
//   [ [ "a", 1 ], [ "e", 20 ] ],
//   [ [ "b", 2 ], [ "d", 10 ] ],
//   [ [ "b", 2 ], [ "e", 20 ] ],
//   [ [ "c", 3 ], [ "d", 10 ] ],
//   [ [ "c", 3 ], [ "e", 20 ] ]
// ]

[...entries.cartesianProduct([x, y], a => entries.max(a))];
// [
//   [ "d", 10 ],
//   [ "e", 20 ],
//   [ "d", 10 ],
//   [ "e", 20 ],
//   [ "d", 10 ],
//   [ "e", 20 ]
// ]
```

<br>
<br>


## References

- [Data.Set.cartesianProduct: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:cartesianProduct)
- [List-Extra.cartesianProduct: elm](https://package.elm-lang.org/packages/elm-community/list-extra/latest/List-Extra#cartesianProduct)
- [itertools.product: Python](https://docs.python.org/3/library/itertools.html#itertools.product)
- [Guava.Lists: Java](https://guava.dev/releases/23.5-jre/api/docs/com/google/common/collect/Lists.html#cartesianProduct-java.util.List-)
- [fast-cartesian-product: @fisker](https://www.npmjs.com/package/fast-cartesian-product)
- [cartesian-product: @izaakschroeder](https://www.npmjs.com/package/cartesian-product)
- [cartesian: @alexindigo](https://www.npmjs.com/package/cartesian)

[cartesianProduct]: https://github.com/nodef/extra-entries/wiki/cartesianProduct
[zip]: https://github.com/nodef/extra-entries/wiki/zip
