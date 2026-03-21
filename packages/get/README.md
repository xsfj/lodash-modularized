# @lodash-modularized/get

A drop-in replacement for `lodash.get`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/get")
```

## Why?

The original `lodash.get` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.get": "npm:@lodash-modularized/get"
  }
}
```

See the main repository for more information.

## License

MIT
