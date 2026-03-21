# @lodash-modularized/reduce

A drop-in replacement for `lodash.reduce`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/reduce")
```

## Why?

The original `lodash.reduce` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.reduce": "npm:@lodash-modularized/reduce"
  }
}
```

See the main repository for more information.

## License

MIT
