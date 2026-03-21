# @lodash-modularized/toarray

A drop-in replacement for `lodash.toarray`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/toarray")
```

## Why?

The original `lodash.toarray` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.toarray": "npm:@lodash-modularized/toarray"
  }
}
```

See the main repository for more information.

## License

MIT
