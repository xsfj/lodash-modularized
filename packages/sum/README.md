# @lodash-modularized/sum

A drop-in replacement for `lodash.sum`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/sum")
```

## Why?

The original `lodash.sum` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.sum": "npm:@lodash-modularized/sum"
  }
}
```

See the main repository for more information.

## License

MIT
