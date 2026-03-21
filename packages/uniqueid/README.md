# @lodash-modularized/uniqueid

A drop-in replacement for `lodash.uniqueid`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/uniqueid")
```

## Why?

The original `lodash.uniqueid` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.uniqueid": "npm:@lodash-modularized/uniqueid"
  }
}
```

See the main repository for more information.

## License

MIT
