# @lodash-modularized/unset

A drop-in replacement for `lodash.unset`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/unset")
```

## Why?

The original `lodash.unset` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.unset": "npm:@lodash-modularized/unset"
  }
}
```

See the main repository for more information.

## License

MIT
