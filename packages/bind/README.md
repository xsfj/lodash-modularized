# @lodash-modularized/bind

A drop-in replacement for `lodash.bind`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/bind")
```

## Why?

The original `lodash.bind` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.bind": "npm:@lodash-modularized/bind"
  }
}
```

See the main repository for more information.

## License

MIT
