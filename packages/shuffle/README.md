# @lodash-modularized/shuffle

A drop-in replacement for `lodash.shuffle`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/shuffle")
```

## Why?

The original `lodash.shuffle` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.shuffle": "npm:@lodash-modularized/shuffle"
  }
}
```

See the main repository for more information.

## License

MIT
