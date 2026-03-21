# @lodash-modularized/split

A drop-in replacement for `lodash.split`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/split")
```

## Why?

The original `lodash.split` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.split": "npm:@lodash-modularized/split"
  }
}
```

See the main repository for more information.

## License

MIT
