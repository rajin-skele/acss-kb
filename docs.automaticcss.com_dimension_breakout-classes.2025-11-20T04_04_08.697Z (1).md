[Skip to main content](https://docs.automaticcss.com/dimension/breakout-classes#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[4.x](https://docs.automaticcss.com/dimension/breakout-classes)

- [4.x](https://docs.automaticcss.com/dimension/breakout-classes)
- [3.x](https://docs.automaticcss.com/3.0/dimension/breakout-classes)

Search````

- [Welcome](https://docs.automaticcss.com/)
- [Getting Started](https://docs.automaticcss.com/dimension/breakout-classes#)

- [Accessibility](https://docs.automaticcss.com/dimension/breakout-classes#)

- [Backgrounds](https://docs.automaticcss.com/dimension/breakout-classes#)

- [Borders & Dividers](https://docs.automaticcss.com/dimension/breakout-classes#)

- [Builder Configuration](https://docs.automaticcss.com/dimension/breakout-classes#)

- [Buttons & Links](https://docs.automaticcss.com/dimension/breakout-classes#)

- [Cards](https://docs.automaticcss.com/dimension/breakout-classes#)

- [Colors](https://docs.automaticcss.com/dimension/breakout-classes#)

- [Columns](https://docs.automaticcss.com/dimension/breakout-classes#)

- [Dimension](https://docs.automaticcss.com/dimension/breakout-classes#)

  - [Object Fit Classes](https://docs.automaticcss.com/dimension/object-fit-classes)
  - [Content Width](https://docs.automaticcss.com/dimension/content-width)
  - [Content Width (Safe)](https://docs.automaticcss.com/dimension/content-width-safe)
  - [Header Height](https://docs.automaticcss.com/dimension/header-height)
  - [Breakout Classes](https://docs.automaticcss.com/dimension/breakout-classes)
  - [Height Classes](https://docs.automaticcss.com/dimension/height-classes)
  - [Aspect Ratio Classes](https://docs.automaticcss.com/dimension/aspect-ratio-classes)
  - [Width Utilities](https://docs.automaticcss.com/dimension/width-utilities)
  - [Boxed Layout](https://docs.automaticcss.com/dimension/boxed-layout)
  - [Scroll Offset](https://docs.automaticcss.com/dimension/scroll-offsets)
  - [Auto Object Fit](https://docs.automaticcss.com/dimension/auto-object-fit)
- [Display & Visibility](https://docs.automaticcss.com/dimension/breakout-classes#)

- [Elements](https://docs.automaticcss.com/dimension/breakout-classes#)

- [Flexbox](https://docs.automaticcss.com/dimension/breakout-classes#)

- [Forms](https://docs.automaticcss.com/dimension/breakout-classes#)

- [Functions](https://docs.automaticcss.com/dimension/breakout-classes#)

- [Fundamentals](https://docs.automaticcss.com/dimension/breakout-classes#)

- [Grids](https://docs.automaticcss.com/dimension/breakout-classes#)

- [Icons](https://docs.automaticcss.com/dimension/breakout-classes#)

- [Layout](https://docs.automaticcss.com/dimension/breakout-classes#)

- [Masks](https://docs.automaticcss.com/dimension/breakout-classes#)

- [Mixins](https://docs.automaticcss.com/dimension/breakout-classes#)

- [Overlays](https://docs.automaticcss.com/dimension/breakout-classes#)

- [Position & Z-index](https://docs.automaticcss.com/dimension/breakout-classes#)

- [Recipes](https://docs.automaticcss.com/recipes)

- [Shadow & Filters](https://docs.automaticcss.com/dimension/breakout-classes#)

- [Spacing](https://docs.automaticcss.com/dimension/breakout-classes#)

- [Textures & Overlays](https://docs.automaticcss.com/textures-overlays)
- [Typography](https://docs.automaticcss.com/dimension/breakout-classes#)

- [Workflow enhancements](https://docs.automaticcss.com/dimension/breakout-classes#)


- [Home page](https://docs.automaticcss.com/)
- Dimension
- Breakout Classes

Version: 4.x

# Breakout Classes

Breakout classes allow you to break an element outside the width confines of its parent. They’re very helpful for making elements wider than their container.

For example, here’s an image in a content-width container, but it’s breaking out to the edges of the viewport because `.breakout--full` has been used.

![Example of Breakout Class](https://docs.automaticcss.com/assets/images/example-breakout-class-8c193d320f88f504d5b502caa728a455.webp)

Example of Breakout Class

Your options for breakout are:

- `.breakout--s` – Equates to 60vw coverage
- `.breakout--m` – Equates to 70vw coverage
- `.breakout--l` – Equates to 80vw coverage
- `.breakout--xl` – Equates to 90vw coverage
- `.breakout--full` – Equates to 100vw coverage

Note: Breakout classes other than “full” will not cause content to breakout on devices below 1280px. Rather, they’ll maintain 100% width because there’s no longer anything to break out of. “Full” will always extend edge to edge, though, even on mobile.

Note: “Full” breakouts can cause a horizontal scrollbar to appear in certain browsers. This is due to the browser misinterpreting the need for a scrollbar on 100vw width elements (because the element goes behind the scrollbar area of the browser, the browser believes it needs to add a horizontal scrollbar. This is most common on Windows devices. If avoiding this issue is important to you, use [Content Grid](https://docs.automaticcss.com/grids/content-grid) to manage content breakouts instead.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Header Height](https://docs.automaticcss.com/dimension/header-height) [Next\\
\\
Height Classes](https://docs.automaticcss.com/dimension/height-classes)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.