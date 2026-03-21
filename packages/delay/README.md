# @lodash-modularized/delay

A drop-in replacement for `lodash.delay`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/delay")
```

## Why?

The original `lodash.delay` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.delay": "npm:@lodash-modularized/delay"
  }
}
```

See the main repository for more information.

## License

MIT
