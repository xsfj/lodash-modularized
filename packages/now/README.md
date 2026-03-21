# @lodash-modularized/now

A drop-in replacement for `lodash.now`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/now")
```

## Why?

The original `lodash.now` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.now": "npm:@lodash-modularized/now"
  }
}
```

See the main repository for more information.

## License

MIT
