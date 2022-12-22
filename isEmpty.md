Check if an iterable is empty.

> Similar: [size], [isEmpty].

<br>

```javascript
function isEmpty(x)
// x: an iterable
```

```javascript
const entries = require('extra-entries');

var x = [["a", 1], ["b", 2], ["c", 3]];
entries.isEmpty(x);
// → false

var x = [];
entries.isEmpty(x);
// → true
```

<br>
<br>


## References

- [Data.List.null: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:null)
- [List.isEmpty: elm](https://package.elm-lang.org/packages/elm/core/latest/List#isEmpty)
- [Array.length: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/length)
- [Array.isEmpty: sugarjs](https://sugarjs.com/docs/#/Array/isEmpty)


[size]: https://github.com/nodef/extra-entries/wiki/size
[isEmpty]: https://github.com/nodef/extra-entries/wiki/isEmpty
