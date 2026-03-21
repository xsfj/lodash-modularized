# @lodash-modularized/flatten

A drop-in replacement for `lodash.flatten`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/flatten")
```

## Why?

The original `lodash.flatten` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.flatten": "npm:@lodash-modularized/flatten"
  }
}
```

See the main repository for more information.

## License

MIT
