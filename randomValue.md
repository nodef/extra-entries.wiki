Pick an arbitrary value.

> Similar: [randomValue], [values], [hasValue].

<br>

```javascript
function randomValue(x, fr)
// x:  entries
// fr: random number generator ([0, 1))
```

```javascript
const entries = require('extra-entries');

var x = [["a", 1], ["b", 2], ["c", 3]];
entries.randomValue(x);
// → 3

entries.randomValue(x);
// → 2
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)

[randomValue]: https://github.com/nodef/extra-entries/wiki/randomValue
[values]: https://github.com/nodef/extra-entries/wiki/values
[hasValue]: https://github.com/nodef/extra-entries/wiki/hasValue
