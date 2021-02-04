Joins entries together.
[:package:](https://www.npmjs.com/package/@extra-entries/join)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-entries)
[:running:](https://npm.runkit.com/@extra-entries/join)
[:vhs:](https://asciinema.org/a/340374)
[:moon:](https://www.npmjs.com/package/@extra-entries/join.min)
[:scroll:](https://unpkg.com/@extra-entries/join/)
[:newspaper:](https://nodef.github.io/extra-entries/)
[:blue_book:](https://github.com/nodef/extra-entries/wiki/)

<br>

```javascript
entries.join(x, [sep], [asc]);
// x:   entries
// sep: separator (,)
// asc: associator (=)
```

```javascript
const entries = require("extra-entries");

var x = [["a", 1], ["b", 2], ["c", 3]];
entries.join(x);
// "a=1,b=2,c=3"

entries.join(x, ", ", " => ");
// "a => 1, b => 2, c => 3"
```

<br>
<br>


## References

- [Array.prototype.join: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join)
