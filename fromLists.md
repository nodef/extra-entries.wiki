Creates entries from lists.
[:package:](https://www.npmjs.com/package/@extra-entries/from-lists)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/from-lists)
[:vhs:](https://asciinema.org/a/340359)
[:moon:](https://www.npmjs.com/package/@extra-entries/from-lists.min)
[:scroll:](https://unpkg.com/@extra-entries/from-lists/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

> Alternatives: [from], [fromLists].

<br>

```javascript
entries.fromLists(ls);
// ls: lists, i.e. [keys, values]
```

```javascript
const entries = require("extra-entries");

var ls = [["a", "b", "c"], [1, 2, 3]];
[...entries.fromLists(ls)];
// [ [ "a", 1 ], [ "b", 2 ], [ "c", 3 ] ]
```

<br>
<br>


## References

- [Array.prototype.entries: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries)

[from]: https://github.com/nodef/extra-entries/wiki/from
[fromLists]: https://github.com/nodef/extra-entries/wiki/fromLists
