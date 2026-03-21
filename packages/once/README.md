# @lodash-modularized/once

A drop-in replacement for `lodash.once`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/once")
```

## Why?

The original `lodash.once` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.once": "npm:@lodash-modularized/once"
  }
}
```

See the main repository for more information.

## License

MIT
