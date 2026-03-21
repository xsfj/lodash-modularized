# @lodash-modularized/clone

A drop-in replacement for `lodash.clone`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/clone")
```

## Why?

The original `lodash.clone` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.clone": "npm:@lodash-modularized/clone"
  }
}
```

See the main repository for more information.

## License

MIT
