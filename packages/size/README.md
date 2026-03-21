# @lodash-modularized/size

A drop-in replacement for `lodash.size`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/size")
```

## Why?

The original `lodash.size` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.size": "npm:@lodash-modularized/size"
  }
}
```

See the main repository for more information.

## License

MIT
