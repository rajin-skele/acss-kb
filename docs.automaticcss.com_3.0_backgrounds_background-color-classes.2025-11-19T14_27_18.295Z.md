[Skip to main content](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes)

- [4.x](https://docs.automaticcss.com/backgrounds/background-color-classes)
- [3.x](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#)

- [Backgrounds](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#)

  - [Background Color Classes](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes)
  - [“Is Background” (.is-bg)](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg)
- [Borders & Dividers](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#)

- [Cards](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#)

- [Colors](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#)

- [Columns](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#)

- [Dimension](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#)

- [Elements](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#)

- [Flexbox](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#)

- [Forms](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#)

- [Functions](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#)

- [Fundamentals](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#)

- [Grids](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#)

- [Icons](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#)

- [Layout](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#)

- [Masks](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#)

- [Mixins](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#)

- [Overlays](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#)

- [Spacing](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#)


- [Home page](https://docs.automaticcss.com/)
- Backgrounds
- Background Color Classes

Version: 3.x

On this page

# Background Color Classes

Background classes allow you to change the background color on-the-fly, whether it’s a section, container, div, or any other boxed element.

While there are dozens of classes to choose from, they all follow the same conventions. If you remember the convention, you’ll be able to recall any color, shade, or transparency without having to look at the documentation.

## Main Color Convention [​](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes\#main-color-convention "Direct link to Main Color Convention")

If you want to set the background color to one of the [main ACSS colors](https://docs.automaticcss.com/3.0/colors/palette-setup), use:

`.bg--[color]`

Example:

```html
<div class="bg--primary"></div>
```

Any active color in your project will work.

## Shade Color Convention [​](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes\#shade-color-convention "Direct link to Shade Color Convention")

If you want to set the background color to a shade of one of your colors, use:

`.bg--[color]-[shade]`

Example:

```html
<div class="bg--primary-light"></div>
```

Shade values are ultra-light, light, medium, dark, ultra-dark, and hover.

## Transparency Color Convention [​](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes\#transparency-color-convention "Direct link to Transparency Color Convention")

If you want to set the background color to a transparent version of one of your colors or shades, use:

`.bg--[color]-trans-[value]``.bg--[color]-[shade]-trans-[value]`

Every main color offers transparent versions. Additionally, you can access transparencies of light, dark, and ultra-dark shades.

Example:

```html
<div class="bg--primary-trans-20"></div>
```

```html
<div class="bg--primary-ultra-dark-trans-20"></div>
```

Transparency values range from 10 to 90 in increments of 10.

## What about background patterns and gradients? [​](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes\#what-about-background-patterns-and-gradients "Direct link to What about background patterns and gradients?")

ACSS supports custom backgrounds, gradients, and overlays via our [Textures & Overlay](https://docs.automaticcss.com/3.0/textures-overlays) s feature.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Reduce Motion](https://docs.automaticcss.com/3.0/accessibility/reduce-motion) [Next\\
\\
“Is Background” (.is-bg)](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg)

- [Main Color Convention](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#main-color-convention)
- [Shade Color Convention](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#shade-color-convention)
- [Transparency Color Convention](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#transparency-color-convention)
- [What about background patterns and gradients?](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes#what-about-background-patterns-and-gradients)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.