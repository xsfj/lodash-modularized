# @lodash-modularized/union

A drop-in replacement for `lodash.union`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/union")
```

## Why?

The original `lodash.union` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.union": "npm:@lodash-modularized/union"
  }
}
```

See the main repository for more information.

## License

MIT
