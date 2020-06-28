Gets value at key. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [get], [getAll], [getPath].<br>
> Similar: [hasPath], [getPath].<br>
> Similar: [get], [set], [remove].

```javascript
entries.get(x, k);
// x: entries
// k: key
```

```javascript
const entries = require('extra-entries');

var x = [['a', 2], ['b', 4], ['c', 6]];
var y = [['x', x], ['e', 10], ['f', 12]];
entries.getPath(y, ['e']);
// 10

entries.getPath(y, ['x', 'b']);
// 4

entries.getPath(y, ['x', 'b', 'c']);
// undefined
```

### references

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)

