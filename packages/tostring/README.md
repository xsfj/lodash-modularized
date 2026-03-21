# @lodash-modularized/tostring

A drop-in replacement for `lodash.tostring`, backed by the main `lodash` package.

## Usage

```js
const fn = require("@lodash-modularized/tostring")
```

## Why?

The original `lodash.tostring` package is not actively maintained.  
This version always pulls from the up-to-date `lodash`.

## Override

```json
{
  "overrides": {
    "lodash.tostring": "npm:@lodash-modularized/tostring"
  }
}
```

See the main repository for more information.

## License

MIT
