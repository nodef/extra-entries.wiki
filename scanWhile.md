Finds key of first entry not passing a test.
[:package:](https://www.npmjs.com/package/@extra-entries/scan-while)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/scan-while)
[:vhs:](https://asciinema.org/a/340389)
[:moon:](https://www.npmjs.com/package/@extra-entries/scan-while.min)
[:scroll:](https://unpkg.com/@extra-entries/scan-while/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

> Alternatives: [scanWhile], [scanUntil].

<br>

```javascript
entries.scanWhile(x, ft);
// x:  entries
// ft: test function (v, k, x)
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 2], ["c", 3], ["d", 2]];
entries.scanWhile(x, v => v % 2 !== 0);
// "b"                       ^

entries.scanWhile(x, v => v % 8 !== 0);
// undefined
```

<br>
<br>


## References

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[scanWhile]: https://github.com/nodef/extra-entries/wiki/scanWhile
[scanUntil]: https://github.com/nodef/extra-entries/wiki/scanUntil
