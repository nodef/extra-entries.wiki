Check if entries has an entry.

> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [randomEntry], [hasEntry].

<br>

```javascript
function hasEntry(x, e, fc, fm)
// x:  entries
// e:  search entry ([k, v])
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const entries = require('extra-entries');

var x = [["a", 1], ["b", 2], ["c", -3]];
entries.hasEntry(x, ["c", 3]);
// → false

entries.hasEntry(x, ["c", 3], (a, b) => Math.abs(a) - Math.abs(b));
// → true

entries.hasEntry(x, ["c", 3], null, v => Math.abs(v));
// → true
```

<br>
<br>


## References

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)


[has]: https://github.com/nodef/extra-entries/wiki/has
[hasValue]: https://github.com/nodef/extra-entries/wiki/hasValue
[hasEntry]: https://github.com/nodef/extra-entries/wiki/hasEntry
[hasSubset]: https://github.com/nodef/extra-entries/wiki/hasSubset
[randomEntry]: https://github.com/nodef/extra-entries/wiki/randomEntry
[hasPath]: https://github.com/nodef/extra-entries/wiki/hasPath
