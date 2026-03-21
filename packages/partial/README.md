# @lodash-modularized/partial

A drop-in replacement for `lodash.partial`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/partial")
```

## Why?

The original `lodash.partial` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.partial": "npm:@lodash-modularized/partial"
  }
}
```

See the main repository for more information.

## License

MIT
