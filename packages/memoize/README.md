# @lodash-modularized/memoize

A drop-in replacement for `lodash.memoize`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/memoize")
```

## Why?

The original `lodash.memoize` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.memoize": "npm:@lodash-modularized/memoize"
  }
}
```

See the main repository for more information.

## License

MIT
