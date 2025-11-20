[Skip to main content](https://docs.automaticcss.com/3.0/functions/fluid-function#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/functions/fluid-function)

- [4.x](https://docs.automaticcss.com/functions/fluid-function)
- [3.x](https://docs.automaticcss.com/3.0/functions/fluid-function)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/functions/fluid-function#)

- [Backgrounds](https://docs.automaticcss.com/3.0/functions/fluid-function#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/functions/fluid-function#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/functions/fluid-function#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/functions/fluid-function#)

- [Cards](https://docs.automaticcss.com/3.0/functions/fluid-function#)

- [Colors](https://docs.automaticcss.com/3.0/functions/fluid-function#)

- [Columns](https://docs.automaticcss.com/3.0/functions/fluid-function#)

- [Dimension](https://docs.automaticcss.com/3.0/functions/fluid-function#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/functions/fluid-function#)

- [Elements](https://docs.automaticcss.com/3.0/functions/fluid-function#)

- [Flexbox](https://docs.automaticcss.com/3.0/functions/fluid-function#)

- [Forms](https://docs.automaticcss.com/3.0/functions/fluid-function#)

- [Functions](https://docs.automaticcss.com/3.0/functions/fluid-function#)

  - [Calc()](https://docs.automaticcss.com/3.0/functions/calc)
  - [ctr() Function](https://docs.automaticcss.com/3.0/functions/ctr)
  - [fluid() Function](https://docs.automaticcss.com/3.0/functions/fluid-function)
  - [percent() Function](https://docs.automaticcss.com/3.0/functions/percent-function)
  - [pow() Function](https://docs.automaticcss.com/3.0/functions/pow-function)
  - [rem() Function](https://docs.automaticcss.com/3.0/functions/rem-function)
- [Fundamentals](https://docs.automaticcss.com/3.0/functions/fluid-function#)

- [Grids](https://docs.automaticcss.com/3.0/functions/fluid-function#)

- [Icons](https://docs.automaticcss.com/3.0/functions/fluid-function#)

- [Layout](https://docs.automaticcss.com/3.0/functions/fluid-function#)

- [Masks](https://docs.automaticcss.com/3.0/functions/fluid-function#)

- [Mixins](https://docs.automaticcss.com/3.0/functions/fluid-function#)

- [Overlays](https://docs.automaticcss.com/3.0/functions/fluid-function#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/functions/fluid-function#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/functions/fluid-function#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/functions/fluid-function#)

- [Spacing](https://docs.automaticcss.com/3.0/functions/fluid-function#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/functions/fluid-function#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/functions/fluid-function#)


- [Home page](https://docs.automaticcss.com/)
- Functions
- fluid() Function

Version: 3.x

On this page

# fluid() Function

**Note:** Functions and mixins are designed for use in the Custom SCSS area of the Automatic.css dashboard. They will not work in the builder inputs or builder CSS.

ACSS users can generate custom clamp functions on the fly without the need for a third-party clamp generator. `Fluid()` allows you to define the minimum and the maximum pixel values while automatically calculating the middle value for you based on your website’s content width and root font size.

Since this is a SCSS function, it can only be used in the custom SCSS area of the ACSS dashboard or ACSS dashboard input fields. However, you can assign the value of the function to a custom property that can then be used anywhere.

## Example: Creating a Custom Property [​](https://docs.automaticcss.com/3.0/functions/fluid-function\#example-creating-a-custom-property "Direct link to Example: Creating a Custom Property")

Let’s say you want to define a new custom font size like `--h1-hero`. Open the custom SCSS area of ACSS and do this:

```css
:root {
    --h1-hero: #{fluid(28,60)};
}
```

Define your new custom property within `:root{}` and set the value to the function. Since you’re in `:root{}`, you must interpolate the function with `#{}`.

You can do the same thing for custom spacing variables or anything that requires a custom `clamp()` function.

## Example: Creating a Custom Utility Class [​](https://docs.automaticcss.com/3.0/functions/fluid-function\#example-creating-a-custom-utility-class "Direct link to Example: Creating a Custom Utility Class")

If you just want to use the fluid() function within a new utility class, you can do so without interpolation because functions work out of the box when you’re using them outside of `:root`.

Here’s an example of how to make a custom gap utility class:

```css
.gap--3xl {
    gap: fluid(60, 80);
}
```

You just have to figure out whether this is truly the best approach for your use case. If you made a new variable called `--space-3xl` using the process outlined in section one, you could then use that new custom property for many things: gap, padding, margin, etc.

It’s a good idea to avoid repeating the same `fluid()` function over and over again. If you’re going to need the same function more than once, consider mapping it to a custom property as we discussed earlier.

Last updated on **Nov 17, 2025**

[Previous\\
\\
ctr() Function](https://docs.automaticcss.com/3.0/functions/ctr) [Next\\
\\
percent() Function](https://docs.automaticcss.com/3.0/functions/percent-function)

- [Example: Creating a Custom Property](https://docs.automaticcss.com/3.0/functions/fluid-function#example-creating-a-custom-property)
- [Example: Creating a Custom Utility Class](https://docs.automaticcss.com/3.0/functions/fluid-function#example-creating-a-custom-utility-class)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.