## gulp tasks to replace
   * `error-detection`
   * `pkg-clean`: deletes current `dist` folder
   * `pkg-css`
      * `sassTask`: creates `fiori-fundamentals.css` and `fiori-fundamentals-ie11.css`, adds auto-prefixes and [cleans-css](https://github.com/jakubpawlowicz/clean-css)
      * `darkSassTask`: this task doesn't ever seem to be called anywhere
      * `componentTask`: outputs individual css files from each scss component file, autoprefix and clean-css
      * `minifyTask`: creates minified versions of all css files
      * `bannerTask`: adds banner to all scss files
   * `pkg-less`
      * creates `less/fiori-fundamnentals.less` and `less/fiori-fundamnentals-ie11.less` from `scss/fiori-fundamnentals.less.scss` and `scss/fiori-fundamnentals-ie11.less.scss`, autoprefixes + cleans
      * replaces `calc(var(foo))` with `~"calc(var(foo))"`
   * `pkg-fonts`: copies `scss/fonts` into `dist/fonts`
   * `pkg-icons`: copies `scss/icons` into `dist/icons`
   * `pkg-images`: minifies svg images from `public/images` using `gulp-imagemin` and copies to `dist/images`. There are currently no svg files there, so we can just copy for now.

## Webpack
* working demo to make `fiori-fundamentals.css` file, but this seems like a lot of overhead for what can be a more direct task
* webpack not really designed for not having `js`, needs additional `index.js` file and a lot of workarounds

## Rollup
* Like webpack, this also seems over-engineered for the task needed.

## Bootstrap Inspired: node-sass, postcss, postcss-cli, clean-css-cli
* `sassTask` replacement: 
```
"node-sass --output-style expanded --source-map true --source-map-contents true --precision 6 scss/all.scss dist2/fiori-fundamentals.css",
```
* `componentTask` + would need to modify to grab top level css files (like core.scss, component.scss, etc)
```
"node-sass scss/components/ -o dist2/components/"
```

* autprefixing replacement (needs to be edited to happen in all files, not just fiori-fundamentals, but for proof of concept):
```
"css:autoprefix": "postcss --use autoprefixer -b 'last 2 versions' < dist2/fiori-fundamentals.css"
```
* cleaning css + minifying: 
```
"cleancss --level 1 --format breaksWith=lf --source-map --source-map-inline-sources --output dist/[foo].min.css"
```
* `lessTask`
  * script to replace `calc(var(foo))` with `~"calc(var(foo)"`, + node-sass + autoprefixer task + clean task
* `pkg-clean`, `pkg-icons`, `pkg-fonts`, `pkg-images` can be replaced by simple delete/copy cli tasks
* `bannerTask` can be replaced with a script to add the following to all css files in dist:
```
/*!
* Fiori Fundamentals v[version]
* Copyright (c) [year] SAP SE or an SAP affiliate company.
* Licensed under Apache License 2.0 (https://github.com/SAP/Fundamental/blob/master/LICENSE)
*/
```