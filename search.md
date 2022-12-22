Finds key of an entry passing a test.

> Alternatives: [search], [searchAll].<br>
> Similar: [find], [search], [searchValue].

<br>

```javascript
function search(x, ft)
// x:  entries
// ft: test function (v, k, x)
```

```javascript
const entries = require('extra-entries');

var x = [["a", 1], ["b", 2], ["c", 3], ["d", 2]];
entries.search(x, v => v === 2);
// → "b"                       ^

entries.search(x, v => v === 4);
// → undefined
```

<br>
<br>


## References

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)


[search]: https://github.com/nodef/extra-entries/wiki/search
[searchAll]: https://github.com/nodef/extra-entries/wiki/searchAll
[find]: https://github.com/nodef/extra-entries/wiki/find
[searchValue]: https://github.com/nodef/extra-entries/wiki/searchValue
