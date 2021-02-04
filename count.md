Counts values which satisfy a test.
[:package:](https://www.npmjs.com/package/@extra-entries/count)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/count)
[:vhs:](https://asciinema.org/a/340345)
[:moon:](https://www.npmjs.com/package/@extra-entries/count.min)
[:scroll:](https://unpkg.com/@extra-entries/count/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

> Alternatives: [count], [countAs].

<br>

```javascript
entries.count(x, ft);
// x:  a map
// ft: test function (v, k, x)
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 1], ["c", 2], ["d", 2], ["e", 4]];
entries.count(x, v => v % 2 === 1);
// 2

entries.count(x, v => v % 2 === 0);
// 3
```

<br>
<br>


## References

- [List-Extra.count: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#count)
- [_.countBy: lodash](https://lodash.com/docs/4.17.15#countBy)
- [Array.count: sugarjs](https://sugarjs.com/docs/#/Array/count)
- [count-iterable-values: @zeke](https://www.npmjs.com/package/count-iterable-values)

[count]: https://github.com/nodef/extra-entries/wiki/count
[countAs]: https://github.com/nodef/extra-entries/wiki/countAs
