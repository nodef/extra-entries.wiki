Counts occurrences of values.
[:package:](https://www.npmjs.com/package/@extra-entries/count-as)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/count-as)
[:vhs:](https://asciinema.org/a/340346)
[:moon:](https://www.npmjs.com/package/@extra-entries/count-as.min)
[:scroll:](https://unpkg.com/@extra-entries/count-as/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

> Alternatives: [count], [countAs].

<br>

```javascript
entries.countAs(x, fm);
// x:  entries
// fm: map function (v, k, x)
// → Map {value => count}
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 1], ["c", 2], ["d", 2], ["e", 4]];
entries.countAs(x);
// Map(3) { 1 => 2, 2 => 2, 4 => 1 }

var x = [["a", 1], ["b", 2], ["c", 3], ["d", 4]];
entries.countAs(x, v => v % 2);
// Map(2) { 1 => 2, 0 => 2 }
```

<br>
<br>


## References

- [List-Extra.count: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#count)
- [_.countBy: lodash](https://lodash.com/docs/4.17.15#countBy)
- [count-iterable-values: @zeke](https://www.npmjs.com/package/count-iterable-values)

[count]: https://github.com/nodef/extra-entries/wiki/count
[countAs]: https://github.com/nodef/extra-entries/wiki/countAs
