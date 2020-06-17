Gets entries without the first entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [head], [tail].

```javascript
entries.tail(x);
// x: entries
```

```javascript
const entries = require('extra-entries');

var x = new Map([['a', 1], ['b', 2], ['c', 3]]);
map.tail(x);
// Map(2) { 'b' => 2, 'c' => 3 }

var x = new Map([['a', 1]]);
map.tail(x);
// Map(0) {}
```

### references

- [Data.List.tail: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:tail)
- [_.tail: lodash](https://lodash.com/docs/4.17.15#tail)

[:running:]: https://npm.runkit.com/@extra-map/tail
[:package:]: https://www.npmjs.com/package/@extra-map/tail
[:moon:]: https://www.npmjs.com/package/@extra-map/tail.min
[:ledger:]: https://unpkg.com/@extra-map/tail/
[head]: https://github.com/nodef/extra-map/wiki/head
[tail]: https://github.com/nodef/extra-map/wiki/tail
[:vhs:]: https://asciinema.org/a/339062
[:running:]: https://npm.runkit.com/@extra-entries/tail
[:package:]: https://www.npmjs.com/package/@extra-entries/tail
[:moon:]: https://www.npmjs.com/package/@extra-entries/tail.min
[:ledger:]: https://unpkg.com/@extra-entries/tail/
