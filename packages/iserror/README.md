# @lodash-modularized/iserror

A drop-in replacement for `lodash.iserror`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/iserror")
```

## Why?

The original `lodash.iserror` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.iserror": "npm:@lodash-modularized/iserror"
  }
}
```

See the main repository for more information.

## License

MIT
