Checks if map has a value.
[:package:](https://www.npmjs.com/package/@extra-entries/has-value)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/has-value)
[:vhs:](https://asciinema.org/a/343722)
[:moon:](https://www.npmjs.com/package/@extra-entries/has-value.min)
[:scroll:](https://unpkg.com/@extra-entries/has-value/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [value], [values], [hasValue].

<br>

```javascript
entries.hasValue(x, v, [fc], [fm]);
// x:  a map
// v:  value?
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 2], ["c", -3]];
entries.hasValue(x, 3);
// false

entries.hasValue(x, 3, (a, b) => Math.abs(a) - Math.abs(b));
// true

entries.hasValue(x, 3, null, v => Math.abs(v));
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
[value]: https://github.com/nodef/extra-entries/wiki/value
[values]: https://github.com/nodef/extra-entries/wiki/values
[hasPath]: https://github.com/nodef/extra-entries/wiki/hasPath
