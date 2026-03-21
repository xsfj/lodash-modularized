# @lodash-modularized/isregexp

A drop-in replacement for `lodash.isregexp`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/isregexp")
```

## Why?

The original `lodash.isregexp` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.isregexp": "npm:@lodash-modularized/isregexp"
  }
}
```

See the main repository for more information.

## License

MIT
