# @lodash-modularized/isnull

A drop-in replacement for `lodash.isnull`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/isnull")
```

## Why?

The original `lodash.isnull` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.isnull": "npm:@lodash-modularized/isnull"
  }
}
```

See the main repository for more information.

## License

MIT
