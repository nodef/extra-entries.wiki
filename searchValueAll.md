Finds keys with given value.
[:package:](https://www.npmjs.com/package/@extra-entries/search-value-all)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/search-value-all)
[:vhs:](https://asciinema.org/a/340393)
[:moon:](https://www.npmjs.com/package/@extra-entries/search-value-all.min)
[:scroll:](https://unpkg.com/@extra-entries/search-value-all/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

> Alternatives: [searchValue], [searchValueAll].<br>
> Similar: [search], [searchValue].

<br>

```javascript
entries.searchValueAll(x, v, [fc], [fm]);
// x:  entries
// v:  search value
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", -2], ["c", 3], ["d", 2], ["e", 5]];
[...entries.searchValueAll(x, 2)];
// [ "d" ]                                ^

[...entries.searchValueAll(x, 2, (a, b) => Math.abs(a) - Math.abs(b))];
// [ "b", "d" ]      ^                    ^

[...entries.searchValueAll(x, 2, null, v => Math.abs(v))];
// [ "b", "d" ]      ^                    ^
```

<br>
<br>


## References

- [List-Extra.elemIndices: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndices)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[searchValue]: https://github.com/nodef/extra-entries/wiki/searchValue
[searchValueAll]: https://github.com/nodef/extra-entries/wiki/searchValueAll
[search]: https://github.com/nodef/extra-entries/wiki/search
