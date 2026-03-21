# @lodash-modularized/create

A drop-in replacement for `lodash.create`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/create")
```

## Why?

The original `lodash.create` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.create": "npm:@lodash-modularized/create"
  }
}
```

See the main repository for more information.

## License

MIT
