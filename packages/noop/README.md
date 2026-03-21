# @lodash-modularized/noop

A drop-in replacement for `lodash.noop`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/noop")
```

## Why?

The original `lodash.noop` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.noop": "npm:@lodash-modularized/noop"
  }
}
```

See the main repository for more information.

## License

MIT
