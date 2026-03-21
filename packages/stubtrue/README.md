# @lodash-modularized/stubtrue

A drop-in replacement for `lodash.stubtrue`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/stubtrue")
```

## Why?

The original `lodash.stubtrue` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.stubtrue": "npm:@lodash-modularized/stubtrue"
  }
}
```

See the main repository for more information.

## License

MIT
