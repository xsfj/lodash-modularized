# @lodash-modularized/keys

A drop-in replacement for `lodash.keys`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/keys")
```

## Why?

The original `lodash.keys` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.keys": "npm:@lodash-modularized/keys"
  }
}
```

See the main repository for more information.

## License

MIT
