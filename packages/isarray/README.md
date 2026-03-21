# @lodash-modularized/isarray

A drop-in replacement for `lodash.isarray`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/isarray")
```

## Why?

The original `lodash.isarray` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.isarray": "npm:@lodash-modularized/isarray"
  }
}
```

See the main repository for more information.

## License

MIT
