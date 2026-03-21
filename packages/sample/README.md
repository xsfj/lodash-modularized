# @lodash-modularized/sample

A drop-in replacement for `lodash.sample`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/sample")
```

## Why?

The original `lodash.sample` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.sample": "npm:@lodash-modularized/sample"
  }
}
```

See the main repository for more information.

## License

MIT
