# @lodash-modularized/min

A drop-in replacement for `lodash.min`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/min")
```

## Why?

The original `lodash.min` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.min": "npm:@lodash-modularized/min"
  }
}
```

See the main repository for more information.

## License

MIT
