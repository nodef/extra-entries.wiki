Finds keys of entries passing a test.
[:package:](https://www.npmjs.com/package/@extra-entries/search-all)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/search-all)
[:vhs:](https://asciinema.org/a/340391)
[:moon:](https://www.npmjs.com/package/@extra-entries/search-all.min)
[:scroll:](https://unpkg.com/@extra-entries/search-all/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

> Alternatives: [search], [searchAll].<br>
> Similar: [search], [searchValue].

<br>

```javascript
entries.searchAll(x, ft);
// x:  entries
// ft: test function (v, k, x)
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 2], ["c", 3], ["d", -2]];
[...entries.searchAll(x, v => v === 2)];
// [ "b" ]           ^

[...entries.searchAll(x, v => Math.abs(v) === 2)];
// [ "b", "d" ]      ^                   ^
```

<br>
<br>


## References

- [List-Extra.elemIndices: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndices)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[search]: https://github.com/nodef/extra-entries/wiki/search
[searchAll]: https://github.com/nodef/extra-entries/wiki/searchAll
[searchValue]: https://github.com/nodef/extra-entries/wiki/searchValue
