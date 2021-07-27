Canonical usage can be found here:

https://commons.wikimedia.org/wiki/User:Aavindraa/common.js

## Choose a mirror

Possible usage patterns for the URL:

* https://cdn.jsdelivr.net/gh/avindra/mikiwedia@main/index.js (CDN [jsdelivr](https://en.wikipedia.org/wiki/JSDelivr))
* https://avindra.github.io/mikiwedia/index.js ([GitHub Pages](https://en.wikipedia.org/wiki/GitHub_Pages))
* https://dra.vin/mikiwedia/index.js ([GitHub Pages](https://en.wikipedia.org/wiki/GitHub_Pages) via my domain)

In short, you need to add code as below to your `common.js`.

Pick a different URL if you so please.

```js
const el = document.createElement("script");
el.type = "module";
el.src = '//dra.vin/mikiwedia/index.js';
document.body.appendChild(el);
```

## Design

Since the JavaScript is loaded as regular ES modules, you'll have to trust that I will retain control of this repository.

If you pick jsdelivr, you will be able to specify the version you want to have "installed", so to speak. Just as an example, you could pick the old `0.2.0` release. Note: don't actually use v0.2.0 as it has known bugs.

https://cdn.jsdelivr.net/gh/avindra/mikiwedia@0.2.0/index.js

Additional design principles for JavaScript-related code:

* Avoid using third-party libraries
* Lazy-load modules with [dynamic imports](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import#dynamic_imports) if necessary (growth)
* Use basic `fetch` whenever possible
* No jQuery - assume Wikimedia removes it one day