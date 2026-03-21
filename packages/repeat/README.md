# @lodash-modularized/repeat

A drop-in replacement for `lodash.repeat`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/repeat")
```

## Why?

The original `lodash.repeat` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.repeat": "npm:@lodash-modularized/repeat"
  }
}
```

See the main repository for more information.

## License

MIT
