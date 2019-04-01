## gulp tasks to replace
   * `error-detection`
   * `pkg-clean`: deletes current `dist` folder
   * `pkg-css`
      * `sassTask`: creates `fiori-fundamentals.css` and `fiori-fundamentals-ie11.css`, adds auto-prefixes and [cleans-css](https://github.com/jakubpawlowicz/clean-css)
      * `darkSassTask`: this task doesn't ever seem to be called anywhere
      * `componentTask`: outputs individual css files from each scss component file, autoprefix and clean-css
      * `minifyTask`: creates minified versions of all css files
      * `bannerTask`
   * `pkg-less`
      * creates `less/fiori-fundamnentals.less` and `less/fiori-fundamnentals-ie11.less` from `scss/fiori-fundamnentals.less.scss` and `scss/fiori-fundamnentals-ie11.less.scss`, autoprefixes + cleans
   * `pkg-fonts`: copies `scss/fonts` into `dist/fonts`
   * `pkg-icons`: copies `scss/icons` into `dist/icons`
   * `pkg-images`: minifies images using `gulp-imagemin` and copies to `dist/images`

## Webpack
* working demo to make `fiori-fundamentals.css` file, but this seems like a lot of overhead for what can be a more direct task
* webpack not really designed for not having `js`, needs additional `index.js` file and a lot of workarounds

## Rollup

## Bootstrap (node-sass, postcss)
* [node-sass](https://github.com/sass/node-sass)
* postcss & postcss-cli
* `sassTask` replacement: 
```
"css:compile": "node-sass --output-style expanded --source-map true --source-map-contents true --precision 6 scss/all.scss dist2/fiori-fundamentals.css",
```
* `minifyTask` + autprefixing replacement: 
```
"css:autoprefix": "postcss --use autoprefixer -b 'last 2 versions' < dist2/fiori-fundamentals.css | postcss --use cssnano > dist2/fiori-fundamentals.min.css"
```
* `pkg-clean`, `pkg-icons`, `pkg-fonts` can be replaced by simple delete/copy cli tasks