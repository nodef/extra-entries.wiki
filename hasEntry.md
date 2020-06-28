Checks if entries has an entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [has], [hasValue], [hasEntry], [hasSubset].<br>
> Similar: [entry], [hasEntry].

```javascript
entries.isEntry(x, e, [fc], [fm]);
// x:  entries
// e:  entry?
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const entries = require('extra-entries');

var x = [['a', 1], ['b', 2], ['c', -3]];
entries.isEntry(x, ['c', 3]);
// false

entries.isEntry(x, ['c', 3], (a, b) => Math.abs(a) - Math.abs(b));
// true

entries.isEntry(x, ['c', 3], null, v => Math.abs(v));
// true
```

### references

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)

