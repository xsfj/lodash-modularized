# @lodash-modularized/without

A drop-in replacement for `lodash.without`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/without")
```

## Why?

The original `lodash.without` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.without": "npm:@lodash-modularized/without"
  }
}
```

See the main repository for more information.

## License

MIT
