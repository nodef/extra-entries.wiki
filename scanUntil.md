Finds key of first entry passing a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [scanWhile], [scanUntil].

```javascript
entries.scanUntil(x, fn);
// x:  entries
// fn: test function (v, k, x)
```

```javascript
const entries = require('extra-entries');

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 2]]);
map.scanUntil(x, v => v % 2 === 0);
// 'b'                       ^

map.scanUntil(x, v => v % 8 === 0);
// undefined
```

### references

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[scanWhile]: https://github.com/nodef/extra-map/wiki/scanWhile
[scanUntil]: https://github.com/nodef/extra-map/wiki/scanUntil
[:vhs:]: https://asciinema.org/a/339045
[:running:]: https://npm.runkit.com/@extra-entries/scan-until
[:package:]: https://www.npmjs.com/package/@extra-entries/scan-until
[:moon:]: https://www.npmjs.com/package/@extra-entries/scan-until.min
[:ledger:]: https://unpkg.com/@extra-entries/scan-until/
