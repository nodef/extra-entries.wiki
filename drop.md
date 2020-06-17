Removes first n entries. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [drop], [drop$].<br>
> Similar: [take], [drop].

```javascript
entries.drop(x, [n]);
// x: entries
// n: number of entries (1)
```

```javascript
const entries = require('extra-entries');

var x = new Map([['a', 1], ['b', 2], ['c', 3], ['d', 4], ['e', 5]]);
map.drop(x, 2);
// Map(3) { 'c' => 3, 'd' => 4, 'e' => 5 }

map.drop(x, 3);
// Map(2) { 'd' => 4, 'e' => 5 }
```

### references

- [Data.List.drop: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:drop)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
- [_.drop: lodash](https://lodash.com/docs/4.17.15#drop)

[:running:]: https://npm.runkit.com/@extra-map/drop
[:package:]: https://www.npmjs.com/package/@extra-map/drop
[:moon:]: https://www.npmjs.com/package/@extra-map/drop.min
[:ledger:]: https://unpkg.com/@extra-map/drop/
[drop]: https://github.com/nodef/extra-map/wiki/drop
[drop$]: https://github.com/nodef/extra-map/wiki/drop$
[take]: https://github.com/nodef/extra-map/wiki/take
[:running:]: https://npm.runkit.com/@extra-entries/drop
[:package:]: https://www.npmjs.com/package/@extra-entries/drop
[:moon:]: https://www.npmjs.com/package/@extra-entries/drop.min
[:ledger:]: https://unpkg.com/@extra-entries/drop/
[:vhs:]: https://asciinema.org/a/340303
