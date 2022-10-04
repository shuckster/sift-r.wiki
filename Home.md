# `sift-r` 📥 docs

```js
import { sift, byPattern } from 'sift-r'
```

- [byPattern()](https://github.com/shuckster/sift-r/wiki/Working-with-arrays#bypattern)
- [sift() call signatures](#sift-call-signatures)
- [Installation / Imports](#installation--imports)

## sift() call signatures

`pattern` means either a `predicate` function, or something that the [match-iz](https://github.com/shuckster/match-iz/wiki) `when()` method supports, because `sift` uses `match-iz` internally.

- When working with [pojos](https://google.com/search?q=javascript+pojo), the pattern is applied to each key/value pair.

- When working with arrays, the pattern is applied to each item in the array.

- When working with `Map`'s, the pattern is applied to the value only, not the key.

### [Working with plain-objects](https://github.com/shuckster/sift-r/wiki/Working-with-plain-objects) ([pojos](https://google.com/search?q=javascript+pojo))

1. sift({ key: [[pattern, value]](https://github.com/shuckster/sift-r/wiki/Working-with-plain-objects#sift-key-pattern-value-key-pattern-value--), key: [pattern, value], ... })
2. sift({ key: value }, [{ key: pattern }](https://github.com/shuckster/sift-r/wiki/Working-with-plain-objects#sift-key-value---key-pattern-))
3. sift({ key: value }, [pattern](https://github.com/shuckster/sift-r/wiki/Working-with-plain-objects#sift-key-value--pattern))
4. sift({ key: value }, [[pattern, pattern, ...]](https://github.com/shuckster/sift-r/wiki/Working-with-plain-objects#sift-key-value--pattern-pattern-))

### [Working with arrays](https://github.com/shuckster/sift-r/wiki/Working-with-arrays)

5. sift([[[pattern, value]](https://github.com/shuckster/sift-r/wiki/Working-with-arrays#siftpattern-value-pattern-value-), [pattern, value], ...])
6. sift([value, value], [[pattern, pattern]](https://github.com/shuckster/sift-r/wiki/Working-with-arrays#siftvalue-value-pattern-pattern))
7. sift([value, value], [pattern](https://github.com/shuckster/sift-r/wiki/Working-with-arrays#siftvalue-value-value-pattern))
8. sift([value, value], [...patterns](https://github.com/shuckster/sift-r/wiki/Working-with-arrays#siftvalue-value-value-patterns))

### [Working with `Map`, `Set`, iterables](https://github.com/shuckster/sift-r/wiki/Working-with-Map,-Set,-iterables)

9. sift([Set | Map | iterable](https://github.com/shuckster/sift-r/wiki/Working-with-Map,-Set,-iterables#working-with-map-set-iterables), ...patterns)

You can find more examples in the [test suite](https://github.com/shuckster/sift-r/tree/master/tests).


## Installation / Imports

```
$ pnpm i sift-r
```

Supports `import`/`require` for ESM/CJS:

```js
// ESM
import { sift, byPattern } from 'sift-r'

// CJS
const { sift, byPattern } = require('sift-r')
```

Browser/UMD version here:

```html
<script src="https://unpkg.com/sift-r/dist/browser/sift-r.browser.js"></script>
<script>
  const { sift, byPattern } = siftr
</script>
```
