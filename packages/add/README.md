# @lodash-modularized/add

A drop-in replacement for `lodash.add`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/add")
```

## Why?

The original `lodash.add` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.add": "npm:@lodash-modularized/add"
  }
}
```

See the main repository for more information.

## License

MIT
