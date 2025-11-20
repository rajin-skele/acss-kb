[Skip to main content](https://docs.automaticcss.com/3.0/functions/ctr#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/functions/ctr)

- [4.x](https://docs.automaticcss.com/functions/ctr)
- [3.x](https://docs.automaticcss.com/3.0/functions/ctr)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/functions/ctr#)

- [Backgrounds](https://docs.automaticcss.com/3.0/functions/ctr#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/functions/ctr#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/functions/ctr#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/functions/ctr#)

- [Cards](https://docs.automaticcss.com/3.0/functions/ctr#)

- [Colors](https://docs.automaticcss.com/3.0/functions/ctr#)

- [Columns](https://docs.automaticcss.com/3.0/functions/ctr#)

- [Dimension](https://docs.automaticcss.com/3.0/functions/ctr#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/functions/ctr#)

- [Elements](https://docs.automaticcss.com/3.0/functions/ctr#)

- [Flexbox](https://docs.automaticcss.com/3.0/functions/ctr#)

- [Forms](https://docs.automaticcss.com/3.0/functions/ctr#)

- [Functions](https://docs.automaticcss.com/3.0/functions/ctr#)

  - [Calc()](https://docs.automaticcss.com/3.0/functions/calc)
  - [ctr() Function](https://docs.automaticcss.com/3.0/functions/ctr)
  - [fluid() Function](https://docs.automaticcss.com/3.0/functions/fluid-function)
  - [percent() Function](https://docs.automaticcss.com/3.0/functions/percent-function)
  - [pow() Function](https://docs.automaticcss.com/3.0/functions/pow-function)
  - [rem() Function](https://docs.automaticcss.com/3.0/functions/rem-function)
- [Fundamentals](https://docs.automaticcss.com/3.0/functions/ctr#)

- [Grids](https://docs.automaticcss.com/3.0/functions/ctr#)

- [Icons](https://docs.automaticcss.com/3.0/functions/ctr#)

- [Layout](https://docs.automaticcss.com/3.0/functions/ctr#)

- [Masks](https://docs.automaticcss.com/3.0/functions/ctr#)

- [Mixins](https://docs.automaticcss.com/3.0/functions/ctr#)

- [Overlays](https://docs.automaticcss.com/3.0/functions/ctr#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/functions/ctr#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/functions/ctr#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/functions/ctr#)

- [Spacing](https://docs.automaticcss.com/3.0/functions/ctr#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/functions/ctr#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/functions/ctr#)


- [Home page](https://docs.automaticcss.com/)
- Functions
- ctr() Function

Version: 3.x

# ctr() Function

**Note:** Functions and mixins are designed for use in the Custom SCSS area of the Automatic.css dashboard. They will not work in the builder inputs or builder CSS.

Sometimes you need to convert a pixel value to rem. If you’re needing to do this in a builder input or custom CSS input, you can simply use our [convert to rem expansion feature](https://docs.automaticcss.com/3.0/workflow-enhancements/prem). If, however, you’re writing custom SCSS and need to convert a pixel value to rem, you can use the `ctr()` function (ctr = convert to rem).

```html
.my-static-spacing-value {
    padding: ctr(24);
}
```

The above example will take 24px and convert it to rem based on your website’s root font size.

Please remember that you can’t use functions within `:root`, so if you need to use this function to define a new custom property, you first need to create a SCSS variable and then interpolate it in `:root`:

```html
$my-custom-value: ctr(24); :root {
    --my-custom-value: #{$my-custom-value};
}
```

Last updated on **Nov 17, 2025**

[Previous\\
\\
Calc()](https://docs.automaticcss.com/3.0/functions/calc) [Next\\
\\
fluid() Function](https://docs.automaticcss.com/3.0/functions/fluid-function)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.