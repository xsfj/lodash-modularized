# @lodash-modularized/trim

A drop-in replacement for `lodash.trim`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/trim")
```

## Why?

The original `lodash.trim` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.trim": "npm:@lodash-modularized/trim"
  }
}
```

See the main repository for more information.

## License

MIT
