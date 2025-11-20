[Skip to main content](https://docs.automaticcss.com/3.0/functions/calc#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/functions/calc)

- [4.x](https://docs.automaticcss.com/functions/calc)
- [3.x](https://docs.automaticcss.com/3.0/functions/calc)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/functions/calc#)

- [Backgrounds](https://docs.automaticcss.com/3.0/functions/calc#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/functions/calc#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/functions/calc#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/functions/calc#)

- [Cards](https://docs.automaticcss.com/3.0/functions/calc#)

- [Colors](https://docs.automaticcss.com/3.0/functions/calc#)

- [Columns](https://docs.automaticcss.com/3.0/functions/calc#)

- [Dimension](https://docs.automaticcss.com/3.0/functions/calc#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/functions/calc#)

- [Elements](https://docs.automaticcss.com/3.0/functions/calc#)

- [Flexbox](https://docs.automaticcss.com/3.0/functions/calc#)

- [Forms](https://docs.automaticcss.com/3.0/functions/calc#)

- [Functions](https://docs.automaticcss.com/3.0/functions/calc#)

  - [Calc()](https://docs.automaticcss.com/3.0/functions/calc)
  - [ctr() Function](https://docs.automaticcss.com/3.0/functions/ctr)
  - [fluid() Function](https://docs.automaticcss.com/3.0/functions/fluid-function)
  - [percent() Function](https://docs.automaticcss.com/3.0/functions/percent-function)
  - [pow() Function](https://docs.automaticcss.com/3.0/functions/pow-function)
  - [rem() Function](https://docs.automaticcss.com/3.0/functions/rem-function)
- [Fundamentals](https://docs.automaticcss.com/3.0/functions/calc#)

- [Grids](https://docs.automaticcss.com/3.0/functions/calc#)

- [Icons](https://docs.automaticcss.com/3.0/functions/calc#)

- [Layout](https://docs.automaticcss.com/3.0/functions/calc#)

- [Masks](https://docs.automaticcss.com/3.0/functions/calc#)

- [Mixins](https://docs.automaticcss.com/3.0/functions/calc#)

- [Overlays](https://docs.automaticcss.com/3.0/functions/calc#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/functions/calc#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/functions/calc#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/functions/calc#)

- [Spacing](https://docs.automaticcss.com/3.0/functions/calc#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/functions/calc#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/functions/calc#)


- [Home page](https://docs.automaticcss.com/)
- Functions
- Calc()

Version: 3.x

On this page

# Calc()

**Note:** Functions and mixins are designed for use in the Custom SCSS area of the Automatic.css dashboard. They will not work in the builder inputs or builder CSS.

The `calc()` function is a standard CSS function that’s not proprietary to Automatic.css. However, this documentation outlines our recommendation for using `calc()` in conjunction with ACSS variables in your workflow.

## Text & Spacing “Tweener” Sizes [​](https://docs.automaticcss.com/3.0/functions/calc\#text--spacing-tweener-sizes "Direct link to Text & Spacing “Tweener” Sizes")

It’s common to need a size in-between what’s available by default in ACSS for text and spacing utilities. You have two options in these cases. You can [create a brand new custom property with `fluid()`](https://docs.automaticcss.com/3.0/functions/fluid-function) or you can quickly use `calc()` and move on. In the majority of cases, `calc()` is probably just fine.

For example, let’s say I’m building a card and I want half of my normal [content gap](https://docs.automaticcss.com/3.0/spacing/contextual-spacing). Rather than making a custom variable, I can simply do this:

```css
gap: calc(var(--content-gap) / 2);
```

Of course, you could create a brand new custom property using the calc function also:

```css
:root {
    --card-gap: calc(var(--content-gap) / 2);
}
```

There’s really no right or wrong here, but using a raw `calc()` function is definitely the quickest and easiest approach. The other approaches would be good if you find yourself repeating the same `calc()` over and over again.

## Colors [​](https://docs.automaticcss.com/3.0/functions/calc\#colors "Direct link to Colors")

You can calc() colors to manipulate existing colors or create news. For example, let’s say I wanted to reduce the saturation of my primary color by 20% and assign that to a new custom property. I can do this:

```css
:root {
    --primary-trans-5: hsl(var(--primary-h) calc(var(--primary-s) / .2) var(--primary-l))
}
```

Here’s a breakdown:

- `hsl()` – Declare a new HSL value.
- `var(--primary-h)` – Reference the primary color’s hue value.
- `calc(var(--primary-s) / .2)` – Reference the primary color’s saturation value and reduce it by 20% using `calc()`.
- `var(--primary-l)` – Reference the primary color’s lightness value.

This is covered in more detail in [Palette Setup](https://docs.automaticcss.com/3.0/colors/palette-setup).

Last updated on **Nov 17, 2025**

[Previous\\
\\
Form Styling Basics](https://docs.automaticcss.com/3.0/forms/form-styling-basics) [Next\\
\\
ctr() Function](https://docs.automaticcss.com/3.0/functions/ctr)

- [Text & Spacing “Tweener” Sizes](https://docs.automaticcss.com/3.0/functions/calc#text--spacing-tweener-sizes)
- [Colors](https://docs.automaticcss.com/3.0/functions/calc#colors)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.