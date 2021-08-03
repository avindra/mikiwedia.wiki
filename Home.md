Canonical usage can be found here:

https://commons.wikimedia.org/wiki/User:Aavindraa/common.js

## Choose a flavor

You can either get the **rolling release**, which will automatically update as needed.

Or, you can pick a specific version courtesy of the CDN cacher.

### 🏎️ Rolling release

Set it up once, and you might just need to do a **hard reload** occasionally to download the new scripts.

* https://cdn.jsdelivr.net/gh/avindra/mikiwedia@main/index.js (CDN [jsdelivr](https://en.wikipedia.org/wiki/JSDelivr))
* https://avindra.github.io/mikiwedia/index.js ([GitHub Pages](https://en.wikipedia.org/wiki/GitHub_Pages))
* https://dra.vin/mikiwedia/index.js ([GitHub Pages](https://en.wikipedia.org/wiki/GitHub_Pages) via my domain)

### 🔢 Specific version

If you pick jsdelivr, you will be able to specify the version you want to have "installed", so to speak. Just as an example, you could pick the old `0.2.0` release. Note: don't actually use v0.2.0 as it has known bugs.

* https://cdn.jsdelivr.net/gh/avindra/mikiwedia@0.2.0/index.js

 * Caching should take care of most concerns, in the event of jsdelivr availability issues.
 * Manually specify new version number to get update

## `common.js` code example

This is the code to use in your [`common.js`](https://commons.wikipedia.org/wiki/Special:MyPage/common.js).

(Note: you can run this in your console to test the script. (Firefox/Chrome: `ctrl`+`shift`+`i`)).

```js
const el = document.createElement("script");
el.type = "module";
el.src = '//dra.vin/mikiwedia/index.js';
document.body.appendChild(el);
```

Incidentally, this is how you can test locally:

```js
const el = document.createElement("script");
el.type = "module";
el.src = 'http://localhost:8000/index.js';
document.body.appendChild(el);
```

## Design

Since the JavaScript is loaded as regular ES modules, you'll have to trust that I will retain control of this repository.

Additional design principles for JavaScript-related code:

* Avoid using third-party libraries
* Lazy-load modules with [dynamic imports](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import#dynamic_imports) if necessary (growth)
* Use basic `fetch` whenever possible
* No jQuery - assume Wikimedia removes it one day

## Features

I'm currently gearing towards improving the `Category` pages.

In lieu of an actual feature list, check `releases` for now:

https://github.com/avindra/mikiwedia/releases