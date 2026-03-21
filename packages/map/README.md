# @lodash-modularized/map

A drop-in replacement for `lodash.map`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/map")
```

## Why?

The original `lodash.map` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.map": "npm:@lodash-modularized/map"
  }
}
```

See the main repository for more information.

## License

MIT
