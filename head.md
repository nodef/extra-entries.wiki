Get first value.

> Similar: [head], [tail].

<br>

```javascript
function head(x, vd?)
// x:  an iterable
// vd: default value
```

```javascript
const entries = require('extra-entries');

var x = [["a", 1], ["b", 2], ["c", 3]];
entries.head(x);
// → [ "a", 1 ]

var x = [];
entries.head(x, ["", -1]);
// → [ "", -1 ]
```

<br>
<br>


## References

- [Data.List.head: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:head)
- [_.head: lodash](https://lodash.com/docs/4.17.15#head)
- [Array.first: sugarjs](https://sugarjs.com/docs/#/Array/first)


[head]: https://github.com/nodef/extra-entries/wiki/head
[tail]: https://github.com/nodef/extra-entries/wiki/tail
