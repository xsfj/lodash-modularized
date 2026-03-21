# @lodash-modularized/uniq

A drop-in replacement for `lodash.uniq`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/uniq")
```

## Why?

The original `lodash.uniq` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.uniq": "npm:@lodash-modularized/uniq"
  }
}
```

See the main repository for more information.

## License

MIT
