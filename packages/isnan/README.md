# @lodash-modularized/isnan

A drop-in replacement for `lodash.isnan`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/isnan")
```

## Why?

The original `lodash.isnan` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.isnan": "npm:@lodash-modularized/isnan"
  }
}
```

See the main repository for more information.

## License

MIT
