This document aims to list all the possible approaches supported by the original `react-axe` library, with an explanation of why they are not a suitable solution to the problem.

## conditional `require`

```js
import React from 'react';
import ReactDOM from 'react-dom';

if (process.env.NODE_ENV !== 'production') {
  var axe = require('react-axe');
  axe(React, ReactDOM, 1000);
}
```

`require` is the CommonJS way to import a module, some bundlers support it out of the box (webpack) but others don't (Rollup).

As [clearly explained by the Rollup author](https://github.com/rollup/rollup/issues/1058#issuecomment-254187433), mixing `import` and `require` is discouraged, and needs a dedicated Rollup plugin to work.

## async `import()`

```js
import React from 'react';
import ReactDOM from 'react-dom';

(async function() {
	if (process.env.NODE_ENV !== 'production') {
	  var axe = await import('react-axe');
	  axe(React, ReactDOM, 1000);
	}
})();
```

The above approach forces the code to run asynchronously, slowing down the whole application startup times.


## static `import`

```js
import React from 'react';
import ReactDOM from 'react-dom';
import axe from 'react-axe';

if (process.env.NODE_ENV !== 'production') {
  axe(React, ReactDOM, 1000);
}
```

This will produce a production bundle which includes `react-axe`, even if it's not used by any application code.
This happens because of the missing [`"sideEffects": false` flag](https://webpack.js.org/guides/tree-shaking/#mark-the-file-as-side-effect-free) in `react-axe`'s `package.json`.

You can use this approach with `react-axe-es`, since it sets the needed flag for you.