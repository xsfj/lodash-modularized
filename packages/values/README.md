# @lodash-modularized/values

A drop-in replacement for `lodash.values`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/values")
```

## Why?

The original `lodash.values` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.values": "npm:@lodash-modularized/values"
  }
}
```

See the main repository for more information.

## License

MIT
