[Skip to main content](https://docs.automaticcss.com/3.0/functions/rem-function#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/functions/rem-function)

- [4.x](https://docs.automaticcss.com/functions/rem-function)
- [3.x](https://docs.automaticcss.com/3.0/functions/rem-function)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/functions/rem-function#)

- [Backgrounds](https://docs.automaticcss.com/3.0/functions/rem-function#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/functions/rem-function#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/functions/rem-function#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/functions/rem-function#)

- [Cards](https://docs.automaticcss.com/3.0/functions/rem-function#)

- [Colors](https://docs.automaticcss.com/3.0/functions/rem-function#)

- [Columns](https://docs.automaticcss.com/3.0/functions/rem-function#)

- [Dimension](https://docs.automaticcss.com/3.0/functions/rem-function#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/functions/rem-function#)

- [Elements](https://docs.automaticcss.com/3.0/functions/rem-function#)

- [Flexbox](https://docs.automaticcss.com/3.0/functions/rem-function#)

- [Forms](https://docs.automaticcss.com/3.0/functions/rem-function#)

- [Functions](https://docs.automaticcss.com/3.0/functions/rem-function#)

  - [Calc()](https://docs.automaticcss.com/3.0/functions/calc)
  - [ctr() Function](https://docs.automaticcss.com/3.0/functions/ctr)
  - [fluid() Function](https://docs.automaticcss.com/3.0/functions/fluid-function)
  - [percent() Function](https://docs.automaticcss.com/3.0/functions/percent-function)
  - [pow() Function](https://docs.automaticcss.com/3.0/functions/pow-function)
  - [rem() Function](https://docs.automaticcss.com/3.0/functions/rem-function)
- [Fundamentals](https://docs.automaticcss.com/3.0/functions/rem-function#)

- [Grids](https://docs.automaticcss.com/3.0/functions/rem-function#)

- [Icons](https://docs.automaticcss.com/3.0/functions/rem-function#)

- [Layout](https://docs.automaticcss.com/3.0/functions/rem-function#)

- [Masks](https://docs.automaticcss.com/3.0/functions/rem-function#)

- [Mixins](https://docs.automaticcss.com/3.0/functions/rem-function#)

- [Overlays](https://docs.automaticcss.com/3.0/functions/rem-function#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/functions/rem-function#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/functions/rem-function#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/functions/rem-function#)

- [Spacing](https://docs.automaticcss.com/3.0/functions/rem-function#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/functions/rem-function#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/functions/rem-function#)


- [Home page](https://docs.automaticcss.com/)
- Functions
- rem() Function

Version: 3.x

# rem() Function

**Note:** Functions and mixins are designed for use in the Custom SCSS area of the Automatic.css dashboard. They will not work in the builder inputs or builder CSS.

ACSS often stores values without units to allow for certain types of calculations. Of course, to use the end result in a variable or a declaration, a unit is required. The rem() function attaches the rem unit to any number or variable.

For example, the $vp-max variable, which stores your website’s width value, is unitless. Let’s say you wanted to create a variable for a specific width, based on your website’s width. Here’s how you can use the rem() function with a simple calculation:

```html
$my-custom-width: rem($vp-max * .33);
```

This will create a variable equaling exactly 1/3 of your website’s width. If your website’s width is 1366, the end result will be 45.078rem if you’re set to 62.5% root font size and 27.173rem if your root font size is set to 100%.

Last updated on **Nov 17, 2025**

[Previous\\
\\
pow() Function](https://docs.automaticcss.com/3.0/functions/pow-function) [Next\\
\\
How to Use a Utility Class](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.