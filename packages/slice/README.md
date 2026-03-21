# @lodash-modularized/slice

A drop-in replacement for `lodash.slice`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/slice")
```

## Why?

The original `lodash.slice` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.slice": "npm:@lodash-modularized/slice"
  }
}
```

See the main repository for more information.

## License

MIT
