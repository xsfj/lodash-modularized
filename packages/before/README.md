# @lodash-modularized/before

A drop-in replacement for `lodash.before`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/before")
```

## Why?

The original `lodash.before` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.before": "npm:@lodash-modularized/before"
  }
}
```

See the main repository for more information.

## License

MIT
