# atoa

```shell
npm install atoa --save
```

# atoa(arraylike, startIndex)

Creates a true array based on `arraylike`, starting at `startIndex`. The `startIndex` argument is optional and defaults to `0`.

```js
var atoa = require('atoa');

function remaining () {
  return atoa(arguments, 1);
}

remaining('skip', 'one', 'two'); // ['one', 'two']
```

# license

mit