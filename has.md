Checks if entries has a key. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [key], [keys], [has].

<br>

```javascript
entries.has(x, k);
// x: entries
// k: key?
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 2], ["c", -3]];
entries.has(x, "d");
// false

entries.has(x, "c");
// true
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
[key]: https://github.com/nodef/extra-entries/wiki/key
[keys]: https://github.com/nodef/extra-entries/wiki/keys
[:running:]: https://npm.runkit.com/@extra-entries/has
[:vhs:]: https://asciinema.org/a/343716
[:package:]: https://www.npmjs.com/package/@extra-entries/has
[:moon:]: https://www.npmjs.com/package/@extra-entries/has.min
[:ledger:]: https://unpkg.com/@extra-entries/has/
[hasPath]: https://github.com/nodef/extra-entries/wiki/hasPath
