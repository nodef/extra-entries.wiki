Get values except first.

> Similar: [head], [tail].

<br>

```javascript
function tail(x)
// x: an iterable
```

```javascript
const entries = require('extra-entries');

var x = [["a", 1], ["b", 2], ["c", 3]];
[...entries.tail(x)];
// → [ [ "b", 2 ], [ "c", 3 ] ]

var x = [["a", 1]];
[...entries.tail(x)];
// → []
```

<br>
<br>


## References

- [Data.List.tail: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:tail)
- [_.tail: lodash](https://lodash.com/docs/4.17.15#tail)

[head]: https://github.com/nodef/extra-entries/wiki/head
[tail]: https://github.com/nodef/extra-entries/wiki/tail
