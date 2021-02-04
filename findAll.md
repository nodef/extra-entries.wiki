Finds values passing a test.
[:package:](https://www.npmjs.com/package/@extra-entries/find-all)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/find-all)
[:vhs:](https://asciinema.org/a/340355)
[:moon:](https://www.npmjs.com/package/@extra-entries/find-all.min)
[:scroll:](https://unpkg.com/@extra-entries/find-all/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

> Alternatives: [find], [findAll].<br>
> Similar: [find], [search], [searchValue].

<br>

```javascript
entries.findAll(x, ft);
// x:  entries
// ft: test function (v, k, x)
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 2], ["c", 3], ["d", 4]];
[...entries.findAll(x, v => v % 2 === 0)];
// [ 2, 4 ]                      ^                   ^

[...entries.findAll(x, v => v % 8 === 0)];
// []
```

<br>
<br>


## References

- [Data.List.find: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:find)
- [List-Extra.find: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#find)
- [Array.find: sugarjs](https://sugarjs.com/docs/#/Array/find)

[find]: https://github.com/nodef/extra-entries/wiki/find
[findAll]: https://github.com/nodef/extra-entries/wiki/findAll
[search]: https://github.com/nodef/extra-entries/wiki/search
[searchValue]: https://github.com/nodef/extra-entries/wiki/searchValue
