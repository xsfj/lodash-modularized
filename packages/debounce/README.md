# @lodash-modularized/debounce

A drop-in replacement for `lodash.debounce`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/debounce")
```

## Why?

The original `lodash.debounce` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.debounce": "npm:@lodash-modularized/debounce"
  }
}
```

See the main repository for more information.

## License

MIT
