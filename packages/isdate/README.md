# @lodash-modularized/isdate

A drop-in replacement for `lodash.isdate`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/isdate")
```

## Why?

The original `lodash.isdate` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.isdate": "npm:@lodash-modularized/isdate"
  }
}
```

See the main repository for more information.

## License

MIT
