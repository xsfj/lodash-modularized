# @lodash-modularized/floor

A drop-in replacement for `lodash.floor`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/floor")
```

## Why?

The original `lodash.floor` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.floor": "npm:@lodash-modularized/floor"
  }
}
```

See the main repository for more information.

## License

MIT
