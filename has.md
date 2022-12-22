Check if entries has a key.

> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [randomKey], [keys], [has].

<br>

```javascript
function has(x, k)
// x: entries
// k: search key
```

```javascript
const entries = require('extra-entries');

var x = [["a", 1], ["b", 2], ["c", -3]];
entries.has(x, "d");
// → false

entries.has(x, "c");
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
[randomKey]: https://github.com/nodef/extra-entries/wiki/randomKey
[keys]: https://github.com/nodef/extra-entries/wiki/keys
[hasPath]: https://github.com/nodef/extra-entries/wiki/hasPath
