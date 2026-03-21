# @lodash-modularized/isbuffer

A drop-in replacement for `lodash.isbuffer`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/isbuffer")
```

## Why?

The original `lodash.isbuffer` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.isbuffer": "npm:@lodash-modularized/isbuffer"
  }
}
```

See the main repository for more information.

## License

MIT
