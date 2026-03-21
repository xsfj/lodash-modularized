# @lodash-modularized/drop

A drop-in replacement for `lodash.drop`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/drop")
```

## Why?

The original `lodash.drop` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.drop": "npm:@lodash-modularized/drop"
  }
}
```

See the main repository for more information.

## License

MIT
