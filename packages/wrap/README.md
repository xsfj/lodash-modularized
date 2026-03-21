# @lodash-modularized/wrap

A drop-in replacement for `lodash.wrap`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/wrap")
```

## Why?

The original `lodash.wrap` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.wrap": "npm:@lodash-modularized/wrap"
  }
}
```

See the main repository for more information.

## License

MIT
