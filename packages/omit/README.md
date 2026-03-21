# @lodash-modularized/omit

A drop-in replacement for `lodash.omit`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/omit")
```

## Why?

The original `lodash.omit` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.omit": "npm:@lodash-modularized/omit"
  }
}
```

See the main repository for more information.

## License

MIT
