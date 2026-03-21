# @lodash-modularized/isboolean

A drop-in replacement for `lodash.isboolean`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/isboolean")
```

## Why?

The original `lodash.isboolean` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.isboolean": "npm:@lodash-modularized/isboolean"
  }
}
```

See the main repository for more information.

## License

MIT
