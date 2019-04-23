## Current 
https://github.com/SAP/fundamental/blob/master/scss/all-ie11.scss#L2
https://github.com/SAP/fundamental/blob/master/scss/components/popover.scss#L45
```
 @if $fd-support-css-var-fallback {
    box-shadow: 0 5px 20px 0 fd-color("neutral", 3), 0 2px 8px 0 fd-color("neutral", 2);
 }
 box-shadow: 0 5px 20px 0 var(--fd-color-neutral-3), 0 2px 8px 0 var(--fd-color-neutral-2);
```


## Future

ideally have some sort of PostCSS process to generate IE11 CSS support
need to work with CSS modules
prefer the syntax (FOR THE DOCS SITE) — not an option https://msdn.microsoft.com/en-us/ie/hh801214(v=vs.94)

```
<!--[if lt IE 9]>
...
<![endif]-->
because then CSS for IE is separated, and not loaded for non IE browsers
```

also possible:

css feature detection
double CSS properties

* Identify approach
* Document approach in new stories on follow on work.
* Investigate during build time (this would be postcss)
* Investigate Post-CSS (for variables)
* Can we polyfill with postcss?
* identify what CSS doesnt work with IE11: https://caniuse.com/#compare=ie+11,firefox+65,firefox+66,chrome+72,chrome+73&compare_cats=CSS
* How are other well developed libraries handling ie11? material ui? bootstrap? 

* generate 2 different files ( one for ie, one for regular)
* do grid in followup story
* jekyll how to inject multiple CSS if ie11
* find libraries for browser detection


* https://github.com/postcss/autoprefixer
* already using
* "Autoprefixer can be used to translate modern CSS Grid syntax into IE 10 and IE 11 syntax, but this polyfill will not work in 100% of cases. This is why it is disabled by default."
     * `grid: "autoplace"`
     * `browsers: ["last 2 versions", "IE 11"]` or add `.browserslistrc`