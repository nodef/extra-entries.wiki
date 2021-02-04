Reduces values to a single value.
[:package:](https://www.npmjs.com/package/@extra-entries/reduce)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/reduce)
[:vhs:](https://asciinema.org/a/340384)
[:moon:](https://www.npmjs.com/package/@extra-entries/reduce.min)
[:scroll:](https://unpkg.com/@extra-entries/reduce/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

> Similar: [map], [reduce], [filter], [filterAt], [reject], [rejectAt].

<br>

```javascript
entries.reduce(x, fr, [acc]);
// x:   entries
// fr:  reduce function (acc, v, k, x)
// acc: initial value
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 2], ["c", 3], ["d", 4]];
entries.reduce(x, (acc, v) => acc+v);
// 10

entries.reduce(x, (acc, v) => acc+v, 100);
// 110
```

<br>
<br>


## References

- [Data.List.reduce: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:reduce)
- [Array.prototype.reduce: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce)
- [iterable_reduce: PHP](https://www.php.net/manual/en/function.iterable-reduce.php)
- [Array.reduce: sugarjs](https://sugarjs.com/docs/#/ES5/Array/reduce)

[map]: https://github.com/nodef/extra-entries/wiki/map
[reduce]: https://github.com/nodef/extra-entries/wiki/reduce
[filter]: https://github.com/nodef/extra-entries/wiki/filter
[filterAt]: https://github.com/nodef/extra-entries/wiki/filterAt
[reject]: https://github.com/nodef/extra-entries/wiki/reject
[rejectAt]: https://github.com/nodef/extra-entries/wiki/rejectAt
