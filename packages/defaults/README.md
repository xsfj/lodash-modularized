# @lodash-modularized/defaults

A drop-in replacement for `lodash.defaults`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/defaults")
```

## Why?

The original `lodash.defaults` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.defaults": "npm:@lodash-modularized/defaults"
  }
}
```

See the main repository for more information.

## License

MIT
