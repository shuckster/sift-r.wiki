# `sift-r` 📥 docs

```js
import { sift } from 'sift-r'
```

## Working with arrays

### sift([[pattern, value], [pattern, value], ...])

```js
// 5:
//
const [strValues, theRest] = sift([
  [isString, 'header'],
  [isString, 1],
  [isString, '# header']
])
```

### sift([value, value], [pattern, pattern])

```js
// 6:
//
const [strValues, theRest] = sift(
  ['header', 1, '# header'],
  [isString, isString, isString]
)
```

### sift([value, value], value-pattern)

```js
// 7:
//
const [strValues, theRest] = sift(
  ['header', 1, '# header'],
  isString
)
```

### sift([value, value], ...value-patterns)

```js
// 8:
//
const [strValues, numValues, theRest] = sift(
  ['header', 1, '# header', 2, false, true],
  isString,
  isNumber
)
```
