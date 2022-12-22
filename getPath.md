Get value at path in nested entries.

> Alternatives: [get], [getAll], [getPath], [hasPath].<br>
> Similar: [get], [set], [remove].

<br>

```javascript
function getPath(x, p)
// x: nested entries
// p: path
```

```javascript
const entries = require('extra-entries');

var x = [["a", 2], ["b", 4], ["c", 6]];
var y = [["x", x], ["e", 10], ["f", 12]];
entries.getPath(y, ["e"]);
// → 10

entries.getPath(y, ["x", "b"]);
// → 4

entries.getPath(y, ["x", "b", "c"]);
// → undefined
```

<br>
<br>


## References

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)


[get]: https://github.com/nodef/extra-entries/wiki/get
[getAll]: https://github.com/nodef/extra-entries/wiki/getAll
[getPath]: https://github.com/nodef/extra-entries/wiki/getPath
[hasPath]: https://github.com/nodef/extra-entries/wiki/hasPath
[set]: https://github.com/nodef/extra-entries/wiki/set
[remove]: https://github.com/nodef/extra-entries/wiki/remove
