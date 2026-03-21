# @lodash-modularized/set

A drop-in replacement for `lodash.set`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/set")
```

## Why?

The original `lodash.set` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.set": "npm:@lodash-modularized/set"
  }
}
```

See the main repository for more information.

## License

MIT
