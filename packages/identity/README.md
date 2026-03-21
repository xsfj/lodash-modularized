# @lodash-modularized/identity

A drop-in replacement for `lodash.identity`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/identity")
```

## Why?

The original `lodash.identity` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.identity": "npm:@lodash-modularized/identity"
  }
}
```

See the main repository for more information.

## License

MIT
