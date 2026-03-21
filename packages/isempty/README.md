# @lodash-modularized/isempty

A drop-in replacement for `lodash.isempty`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/isempty")
```

## Why?

The original `lodash.isempty` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.isempty": "npm:@lodash-modularized/isempty"
  }
}
```

See the main repository for more information.

## License

MIT
