# @lodash-modularized/forin

A drop-in replacement for `lodash.forin`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/forin")
```

## Why?

The original `lodash.forin` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.forin": "npm:@lodash-modularized/forin"
  }
}
```

See the main repository for more information.

## License

MIT
