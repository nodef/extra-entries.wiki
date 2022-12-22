Check if value is an iterable.

<br>

```javascript
function is(v)
// v: a value
```

```javascript
const entries = require('extra-entries');

entries.is([["a", 1], ["b", 2]]);
// → true

entries.is([]);
// → true

entries.is(1);
// → false
```

<br>
<br>


## References

- [Array.isArray: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/isArray)
- [Array.isArray: sugarjs](https://sugarjs.com/docs/#/ES5/Array/isArray)
