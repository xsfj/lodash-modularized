# @lodash-modularized/join

A drop-in replacement for `lodash.join`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/join")
```

## Why?

The original `lodash.join` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.join": "npm:@lodash-modularized/join"
  }
}
```

See the main repository for more information.

## License

MIT
