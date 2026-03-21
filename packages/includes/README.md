# @lodash-modularized/includes

A drop-in replacement for `lodash.includes`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/includes")
```

## Why?

The original `lodash.includes` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.includes": "npm:@lodash-modularized/includes"
  }
}
```

See the main repository for more information.

## License

MIT
