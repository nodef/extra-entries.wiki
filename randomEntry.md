Pick an arbitrary entry.

> Similar: [randomEntry], [hasEntry].

<br>

```javascript
function randomEntry(x, fr)
// x:  entries
// fr: random number generator ([0, 1))
```

```javascript
const entries = require('extra-entries');

var x = [["a", 1], ["b", 2], ["c", 3]];
entries.randomEntry(x);
// → [ "c", 3 ]

entries.randomEntry(x);
// → [ "b", 2 ]
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)


[randomEntry]: https://github.com/nodef/extra-entries/wiki/randomEntry
[hasEntry]: https://github.com/nodef/extra-entries/wiki/hasEntry
