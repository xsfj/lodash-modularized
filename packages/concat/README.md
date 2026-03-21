# @lodash-modularized/concat

A drop-in replacement for `lodash.concat`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/concat")
```

## Why?

The original `lodash.concat` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.concat": "npm:@lodash-modularized/concat"
  }
}
```

See the main repository for more information.

## License

MIT
