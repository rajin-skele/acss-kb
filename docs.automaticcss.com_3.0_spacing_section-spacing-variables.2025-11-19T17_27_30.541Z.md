[Skip to main content](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables)

- [4.x](https://docs.automaticcss.com/spacing/section-spacing-variables)
- [3.x](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables#)

- [Backgrounds](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables#)

- [Cards](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables#)

- [Colors](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables#)

- [Columns](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables#)

- [Dimension](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables#)

- [Elements](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables#)

- [Flexbox](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables#)

- [Forms](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables#)

- [Functions](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables#)

- [Fundamentals](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables#)

- [Grids](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables#)

- [Icons](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables#)

- [Layout](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables#)

- [Masks](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables#)

- [Mixins](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables#)

- [Overlays](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables#)

- [Spacing](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables#)

  - [Padding Classes](https://docs.automaticcss.com/3.0/spacing/padding-classes)
  - [Contextual Spacing](https://docs.automaticcss.com/3.0/spacing/contextual-spacing)
  - [Gap Utilities](https://docs.automaticcss.com/3.0/spacing/gap-utilities)
  - [Header Padding Classes](https://docs.automaticcss.com/3.0/spacing/header-padding-classes)
  - [Margin Classes](https://docs.automaticcss.com/3.0/spacing/margin-classes)
  - [Section Padding Classes](https://docs.automaticcss.com/3.0/spacing/section-padding-classes)
  - [Section Spacing Setup](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup)
  - [Section Spacing Variables](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables)
  - [Smart Spacing](https://docs.automaticcss.com/3.0/spacing/smart-spacing)
  - [Spacing Variables](https://docs.automaticcss.com/3.0/spacing/spacing-variables)
  - [Standard Spacing Setup](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup)
- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables#)


- [Home page](https://docs.automaticcss.com/)
- Spacing
- Section Spacing Variables

Version: 3.x

# Section Spacing Variables

Section Spacing Variables are variables you can use to change the block padding of section elements or to assign your website’s gutter value to a top level container.

By default, ACSS generates section spacing variables across all t-shirt sizes following the syntax `var(--section-space-{size})` along with a `var(--gutter)` variable.

Remember, “M” (medium) section spacing is added by default to top level section elements. And, generally, section padding classes are the best way to adjust the spacing values of a section, but if you want to create a custom section class and assign custom values to it, this is a good use case for Section Spacing Variables.

In the below example, we’re going to create a .hero class that’s going to set all our “Hero” sections to XL block padding.

```scss
.hero {
    padding-block: var(--section-space-xl);
}
```

If you ever need “tweener” sizes or micro-adjustments, you can use a `calc()` function. In the example below, we’re choosing “L” for our section spacing value, but making it 10% bigger.

```scss
.hero {
    padding-block: calc(var(--section-space-l) * 1.1);
}
```

As a final example, the code below demonstrates how we can use a `<div>`\- as a section without having to semantically make it a section:

```html
<section>...</section>
<section>...</section>
<div class="ad-container">...</div>
<section>...</section>

.ad-container {
    padding-block: var(--section-space-m);
    padding-inline: var(--gutter);
}
```

Since the Ad Container sin’t a `<section>` element, it doesn’t get section spacing by default. But, we can easily assign it to have default section spacing using the Section Spacing variables.

Recommended: Read more about [regular spacing variables here](https://docs.automaticcss.com/3.0/spacing/spacing-variables), where we go into more detail on advanced use cases.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Section Spacing Setup](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup) [Next\\
\\
Smart Spacing](https://docs.automaticcss.com/3.0/spacing/smart-spacing)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.