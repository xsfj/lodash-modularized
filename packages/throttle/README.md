# @lodash-modularized/throttle

A drop-in replacement for `lodash.throttle`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/throttle")
```

## Why?

The original `lodash.throttle` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.throttle": "npm:@lodash-modularized/throttle"
  }
}
```

See the main repository for more information.

## License

MIT
