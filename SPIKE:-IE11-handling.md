## What CSS is currently being used in fundamental that is not supported by IE11
   * https://caniuse.com/#compare=ie+11,firefox+65,firefox+66,chrome+72,chrome+73&compare_cats=CSS
   * `:read-only` https://caniuse.com/#feat=css-read-only-write
   * `text-rendering: optimizeLegibility` https://caniuse.com/#feat=kerning-pairs-ligatures
   * `:focus-within` https://caniuse.com/#feat=css-focus-within
   * `::placeholder` https://caniuse.com/#feat=css-placeholder
   * CSS variables
     * https://github.com/SAP/fundamental/issues/1244
   * grid (handle at later date)
      * "Autoprefixer can be used to translate modern CSS Grid syntax into IE 10 and IE 11 syntax, but this 
         polyfill will not work in 100% of cases. This is why it is disabled by default."
     * `grid: "autoplace"`
     * `browsers: ["last 2 versions", "IE 11"]` or add `.browserslistrc`

## Current Handling
https://github.com/SAP/fundamental/blob/master/scss/all-ie11.scss#L2
https://github.com/SAP/fundamental/blob/master/scss/components/popover.scss#L45
```
 @if $fd-support-css-var-fallback {
    box-shadow: 0 5px 20px 0 fd-color("neutral", 3), 0 2px 8px 0 fd-color("neutral", 2);
 }
 box-shadow: 0 5px 20px 0 var(--fd-color-neutral-3), 0 2px 8px 0 var(--fd-color-neutral-2);
```

results in `fiori-fundamentals.css` and `fiori-fundamentals-ie11.css`

## Changes Needed


### How are other well developed libraries handling ie11? material ui? bootstrap? 


### PostCSS config changes
* https://github.com/MadLittleMods/postcss-css-variables
   * 

### Jekyll: handling IE11
* find libraries for browser detection

### How to advise consumers to handle IE11

