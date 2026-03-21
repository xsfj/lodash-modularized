# @lodash-modularized/merge

A drop-in replacement for `lodash.merge`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/merge")
```

## Why?

The original `lodash.merge` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.merge": "npm:@lodash-modularized/merge"
  }
}
```

See the main repository for more information.

## License

MIT
