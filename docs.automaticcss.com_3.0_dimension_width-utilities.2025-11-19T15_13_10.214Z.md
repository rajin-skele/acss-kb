[Skip to main content](https://docs.automaticcss.com/3.0/dimension/width-utilities#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/dimension/width-utilities)

- [4.x](https://docs.automaticcss.com/dimension/width-utilities)
- [3.x](https://docs.automaticcss.com/3.0/dimension/width-utilities)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/dimension/width-utilities#)

- [Backgrounds](https://docs.automaticcss.com/3.0/dimension/width-utilities#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/dimension/width-utilities#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/dimension/width-utilities#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/dimension/width-utilities#)

- [Cards](https://docs.automaticcss.com/3.0/dimension/width-utilities#)

- [Colors](https://docs.automaticcss.com/3.0/dimension/width-utilities#)

- [Columns](https://docs.automaticcss.com/3.0/dimension/width-utilities#)

- [Dimension](https://docs.automaticcss.com/3.0/dimension/width-utilities#)

  - [Object Fit Classes](https://docs.automaticcss.com/3.0/dimension/object-fit-classes)
  - [Content Width](https://docs.automaticcss.com/3.0/dimension/content-width)
  - [Content Width (Safe)](https://docs.automaticcss.com/3.0/dimension/content-width-safe)
  - [Header Height](https://docs.automaticcss.com/3.0/dimension/header-height)
  - [Breakout Classes](https://docs.automaticcss.com/3.0/dimension/breakout-classes)
  - [Height Classes](https://docs.automaticcss.com/3.0/dimension/height-classes)
  - [Aspect Ratio Classes](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes)
  - [Width Utilities](https://docs.automaticcss.com/3.0/dimension/width-utilities)
  - [Boxed Layout](https://docs.automaticcss.com/3.0/dimension/boxed-layout)
  - [Scroll Offset](https://docs.automaticcss.com/3.0/dimension/scroll-offsets)
  - [Auto Object Fit](https://docs.automaticcss.com/3.0/dimension/auto-object-fit)
- [Display & Visibility](https://docs.automaticcss.com/3.0/dimension/width-utilities#)

- [Elements](https://docs.automaticcss.com/3.0/dimension/width-utilities#)

- [Flexbox](https://docs.automaticcss.com/3.0/dimension/width-utilities#)

- [Forms](https://docs.automaticcss.com/3.0/dimension/width-utilities#)

- [Functions](https://docs.automaticcss.com/3.0/dimension/width-utilities#)

- [Fundamentals](https://docs.automaticcss.com/3.0/dimension/width-utilities#)

- [Grids](https://docs.automaticcss.com/3.0/dimension/width-utilities#)

- [Icons](https://docs.automaticcss.com/3.0/dimension/width-utilities#)

- [Layout](https://docs.automaticcss.com/3.0/dimension/width-utilities#)

- [Masks](https://docs.automaticcss.com/3.0/dimension/width-utilities#)

- [Mixins](https://docs.automaticcss.com/3.0/dimension/width-utilities#)

- [Overlays](https://docs.automaticcss.com/3.0/dimension/width-utilities#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/dimension/width-utilities#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/dimension/width-utilities#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/dimension/width-utilities#)

- [Spacing](https://docs.automaticcss.com/3.0/dimension/width-utilities#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/dimension/width-utilities#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/dimension/width-utilities#)


- [Home page](https://docs.automaticcss.com/)
- Dimension
- Width Utilities

Version: 3.x

On this page

# Width Utilities

Width utilities control the width (inline-size) of elements.

Unlike most frameworks, width utilities are not mapped to percentages in ACSS. Rather, they’re a calculation based on your website’s [Content Width](https://docs.automaticcss.com/3.0/dimension/content-width). This is much more useful, since percentages cause complications with the responsive size of elements.

## 10-90 Width Classes (New) [​](https://docs.automaticcss.com/3.0/dimension/width-utilities\#10-90-width-classes-new "Direct link to 10-90 Width Classes (New)")

The syntax for width classes is `.width--[value]` with the value being 10-90 in increments of 10.

The output for these width classes is:

```css
calc(var(--content-width) * .2)
```

As mentioned previously, this results in a fixed width calculation rather than a percent value. Since the `.width--` classes also set a max-inline size of 100%, they’re automatically responsive and won’t create overflow issues.

## XS-XXL Width Classes (Old) [​](https://docs.automaticcss.com/3.0/dimension/width-utilities\#xs-xxl-width-classes-old "Direct link to XS-XXL Width Classes (Old)")

Prior to v3.0, .width– classes followed our traditional t-shirt size syntax of XS-XXL.

For example, `.width--l` or `.width--s`.

These classes still exist in the framework and are still valid. We haven’t put them behind a deprecation flag because they contribute hardly anything to the overall stylesheet.

## Special Width Classes [​](https://docs.automaticcss.com/3.0/dimension/width-utilities\#special-width-classes "Direct link to Special Width Classes")

ACSS contains the following special width classes that exist outside of the above syntaxes.

- `.content-width` and `var(--content-width)`. These match the [content width](https://docs.automaticcss.com/3.0/dimension/content-width) of your website.
- `.content-width--safe` and `var(--content-width-safe)`. These “ [safe content width](https://docs.automaticcss.com/3.0/dimension/content-width-safe)” utilities establish content width along with a virtual gutter.
- `.width--full` is for setting an element to 100% width.

## Width Variables [​](https://docs.automaticcss.com/3.0/dimension/width-utilities\#width-variables "Direct link to Width Variables")

All of the above utilities are available as variables using the syntax `var(--width-[value])`.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Aspect Ratio Classes](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes) [Next\\
\\
Boxed Layout](https://docs.automaticcss.com/3.0/dimension/boxed-layout)

- [10-90 Width Classes (New)](https://docs.automaticcss.com/3.0/dimension/width-utilities#10-90-width-classes-new)
- [XS-XXL Width Classes (Old)](https://docs.automaticcss.com/3.0/dimension/width-utilities#xs-xxl-width-classes-old)
- [Special Width Classes](https://docs.automaticcss.com/3.0/dimension/width-utilities#special-width-classes)
- [Width Variables](https://docs.automaticcss.com/3.0/dimension/width-utilities#width-variables)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.