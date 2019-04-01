## Needs to accomplish:
1. build `fiori-fundamental.css` & `fiori-fundamentals.min.css`
1. gulp tasks to replace:
   * `error-detection`
   * `pkg-clean`
      * deletes current `dist` folder
   * `pkg-css`
      * `sassTask`: creates `fiori-fundamentals.css` and `fiori-fundamentals-ie11.css`, adds auto-prefixes and [cleans-css](https://github.com/jakubpawlowicz/clean-css)
      * `darkSassTask`: this task doesn't actually seem to output anything
   * 'pkg-fonts
   * 'pkg-icons'
   * 'pkg-images'

## Webpack
* working demo to make `fiori-fundamentals.css` file, but this seems like a lot of overhead for what can be a more direct task
* webpack not really designed for not having `js`, needs additional `index.js` file and a lot of workarounds

## Rollup

## Bootstrap
* [node-sass](https://github.com/sass/node-sass)