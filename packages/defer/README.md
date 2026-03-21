# @lodash-modularized/defer

A drop-in replacement for `lodash.defer`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/defer")
```

## Why?

The original `lodash.defer` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.defer": "npm:@lodash-modularized/defer"
  }
}
```

See the main repository for more information.

## License

MIT
