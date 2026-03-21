# @lodash-modularized/constant

A drop-in replacement for `lodash.constant`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/constant")
```

## Why?

The original `lodash.constant` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.constant": "npm:@lodash-modularized/constant"
  }
}
```

See the main repository for more information.

## License

MIT
