# @lodash-modularized/isundefined

A drop-in replacement for `lodash.isundefined`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/isundefined")
```

## Why?

The original `lodash.isundefined` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.isundefined": "npm:@lodash-modularized/isundefined"
  }
}
```

See the main repository for more information.

## License

MIT
