# @lodash-modularized/range

A drop-in replacement for `lodash.range`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/range")
```

## Why?

The original `lodash.range` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.range": "npm:@lodash-modularized/range"
  }
}
```

See the main repository for more information.

## License

MIT
