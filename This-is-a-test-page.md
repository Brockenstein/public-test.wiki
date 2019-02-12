## Introduction

AJD Template is meant to be a skeleton version of HTML and SASS to speed up Development on AJD Themes.

## Understanding what you can do and change

### Add unique SVG images

1. Save your illustration as an SVG
2. Compress your SVG https://jakearchibald.github.io/svgomg/ (Make sure 'remove ViewBox' is disabled but 'Prefer viewBox to width/height' is enabled)
3. Change the stroke color to `REPLACEME`
4. Encode SVG for background image http://codepen.io/jakob-e/pen/doMoML
5. Search for `REPLACEME` and replace it with `#{$icon-color}`
6. Then you place that background image css into the following code and of course give it a name 
```
@mixin ico-[your icon name here]($icon-color:#000) {
    $icon-color: svg-color-replace("#{$icon-color}"); //this function changes the color to svg compatible format
    [Your Background image css here]
}
```
7. Then you can call that SVG wherever you want like this
```
.class {
    @include ico-test(#ccc);
}
```

### Add or remove sticky functionality

All you need to do for this is to add or remove the class `js-ajd-sticky` which is by default on the `id="ajd_header"`. You can move this class to any element you want but it should only be used once on the page.