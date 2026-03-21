# @lodash-modularized/foreach

A drop-in replacement for `lodash.foreach`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/foreach")
```

## Why?

The original `lodash.foreach` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.foreach": "npm:@lodash-modularized/foreach"
  }
}
```

See the main repository for more information.

## License

MIT
