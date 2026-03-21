# @lodash-modularized/filter

A drop-in replacement for `lodash.filter`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/filter")
```

## Why?

The original `lodash.filter` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.filter": "npm:@lodash-modularized/filter"
  }
}
```

See the main repository for more information.

## License

MIT
