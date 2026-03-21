# @lodash-modularized/isnative

A drop-in replacement for `lodash.isnative`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/isnative")
```

## Why?

The original `lodash.isnative` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.isnative": "npm:@lodash-modularized/isnative"
  }
}
```

See the main repository for more information.

## License

MIT
