Pick an arbitrary key.

> Similar: [randomKey], [keys], [has].

<br>

```javascript
function randomKey(x, fr)
// x:  entries
// fr: random number generator ([0, 1))
```

```javascript
const entries = require('extra-entries');

var x = [["a", 1], ["b", 2], ["c", 3]];
entries.randomKey(x);
// → "c"

entries.randomKey(x);
// → "b"
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)


[randomKey]: https://github.com/nodef/extra-entries/wiki/randomKey
[keys]: https://github.com/nodef/extra-entries/wiki/keys
[has]: https://github.com/nodef/extra-entries/wiki/has
