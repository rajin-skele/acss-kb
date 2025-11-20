[Skip to main content](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes)

- [4.x](https://docs.automaticcss.com/dimension/aspect-ratio-classes)
- [3.x](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes#)

- [Backgrounds](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes#)

- [Cards](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes#)

- [Colors](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes#)

- [Columns](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes#)

- [Dimension](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes#)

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
- [Display & Visibility](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes#)

- [Elements](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes#)

- [Flexbox](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes#)

- [Forms](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes#)

- [Functions](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes#)

- [Fundamentals](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes#)

- [Grids](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes#)

- [Icons](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes#)

- [Layout](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes#)

- [Masks](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes#)

- [Mixins](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes#)

- [Overlays](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes#)

- [Spacing](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes#)


- [Home page](https://docs.automaticcss.com/)
- Dimension
- Aspect Ratio Classes

Version: 3.x

On this page

# Aspect Ratio Classes

ACSS’ Aspect Ratio classes empower you to change the aspect ratio of boxes, images, images in figure tags, and iframes on the fly.

> The `aspect-ratio` CSS property allows you to define the desired width-to-height ratio of an element’s box. This means that even if the parent container or viewport size changes, the browser will adjust the element’s dimensions to maintain the specified width-to-height ratio. The specified aspect ratio is used in the calculation of auto sizes and some other layout functions.
>
> [Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/aspect-ratio)

Simply add one of the following classes to an image or iframe to set the aspect ratio. By default, the object-fit of images will be set to cover to avoid warping the image.

- `aspect--1-1`
- `aspect--1-2`
- `aspect--2-1`
- `aspect--2-3`
- `aspect--3-2`
- `aspect--3-4`
- `aspect--4-3`
- `aspect--16-9`
- `aspect--9-16`

## Changing aspect ratio at breakpoints [​](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes\#changing-aspect-ratio-at-breakpoints "Direct link to Changing aspect ratio at breakpoints")

ACSS also provides breakpoint utilities for changing the aspect ratio at each breakpoint. All the same ratios are available via the provided convention: `aspect--[breakpoint]-[ratio]`.

For example, `.aspect--m-16-9` will change the aspect ratio to 16×9 at the “M” breakpoint.

## Troubleshooting Aspect Ratio [​](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes\#troubleshooting-aspect-ratio "Direct link to Troubleshooting Aspect Ratio")

At least one of an element’s size declarations needs to be unset or automatic for `aspect-ratio` to have any effect. If neither the width nor height is an automatic or unset size, then the provided aspect ratio will do nothing.

There are also certain situations where the aspect ratio cannot be achieved due to the constraints of a parent container. If you’re having trouble getting aspect ratio classes to work, post in the [support community](https://community.automaticcss.com/) so we can help you.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Height Classes](https://docs.automaticcss.com/3.0/dimension/height-classes) [Next\\
\\
Width Utilities](https://docs.automaticcss.com/3.0/dimension/width-utilities)

- [Changing aspect ratio at breakpoints](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes#changing-aspect-ratio-at-breakpoints)
- [Troubleshooting Aspect Ratio](https://docs.automaticcss.com/3.0/dimension/aspect-ratio-classes#troubleshooting-aspect-ratio)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.