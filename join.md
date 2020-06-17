Joins entries together. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
entries.join(x, [sep], [asc]);
// x:   entries
// sep: separator (,)
// asc: associator (=)
```

```javascript
const entries = require('extra-entries');

var x = new Map([['a', 1], ['b', 2], ['c', 3]]);
map.join(x);
// 'a=1,b=2,c=3'

map.join(x, ', ', ' => ');
// 'a => 1, b => 2, c => 3'
```

### references

- [Array.prototype.join: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join)

[:running:]: https://npm.runkit.com/@extra-map/join
[:package:]: https://www.npmjs.com/package/@extra-map/join
[:moon:]: https://www.npmjs.com/package/@extra-map/join.min
[:ledger:]: https://unpkg.com/@extra-map/join/
[:vhs:]: https://asciinema.org/a/340126
[:running:]: https://npm.runkit.com/@extra-entries/join
[:package:]: https://www.npmjs.com/package/@extra-entries/join
[:moon:]: https://www.npmjs.com/package/@extra-entries/join.min
[:ledger:]: https://unpkg.com/@extra-entries/join/
