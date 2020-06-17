Checks if any value satisfies a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [some], [every].

```javascript
entries.some(x, fn);
// x:  entries
// fn: test function (v, k, x)
```

```javascript
const entries = require('extra-entries');

var x = new Map([['a', 1], ['b', 2], ['c', -3], ['d', -4]]);
map.some(x, v => v > 10);
// false

map.some(x, v => v < 0);
// true
```

### references

- [Array.prototype.some: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/some)
- [any: Python](https://docs.python.org/3/library/functions.html#any)
- [Array.some: sugarjs](https://sugarjs.com/docs/#/Array/some)

[:running:]: https://npm.runkit.com/@extra-map/some
[:package:]: https://www.npmjs.com/package/@extra-map/some
[:moon:]: https://www.npmjs.com/package/@extra-map/some.min
[:ledger:]: https://unpkg.com/@extra-map/some/
[some]: https://github.com/nodef/extra-map/wiki/some
[every]: https://github.com/nodef/extra-map/wiki/every
[:vhs:]: https://asciinema.org/a/339056
[:running:]: https://npm.runkit.com/@extra-entries/some
[:package:]: https://www.npmjs.com/package/@extra-entries/some
[:moon:]: https://www.npmjs.com/package/@extra-entries/some.min
[:ledger:]: https://unpkg.com/@extra-entries/some/
