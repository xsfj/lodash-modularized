# @lodash-modularized/tonumber

A drop-in replacement for `lodash.tonumber`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/tonumber")
```

## Why?

The original `lodash.tonumber` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.tonumber": "npm:@lodash-modularized/tonumber"
  }
}
```

See the main repository for more information.

## License

MIT
