# @lodash-modularized/mean

A drop-in replacement for `lodash.mean`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/mean")
```

## Why?

The original `lodash.mean` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.mean": "npm:@lodash-modularized/mean"
  }
}
```

See the main repository for more information.

## License

MIT
