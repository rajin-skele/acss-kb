[Skip to main content](https://docs.automaticcss.com/3.0/mixins/border-mixin#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/mixins/border-mixin)

- [4.x](https://docs.automaticcss.com/mixins/border-mixin)
- [3.x](https://docs.automaticcss.com/3.0/mixins/border-mixin)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/mixins/border-mixin#)

- [Backgrounds](https://docs.automaticcss.com/3.0/mixins/border-mixin#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/mixins/border-mixin#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/mixins/border-mixin#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/mixins/border-mixin#)

- [Cards](https://docs.automaticcss.com/3.0/mixins/border-mixin#)

- [Colors](https://docs.automaticcss.com/3.0/mixins/border-mixin#)

- [Columns](https://docs.automaticcss.com/3.0/mixins/border-mixin#)

- [Dimension](https://docs.automaticcss.com/3.0/mixins/border-mixin#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/mixins/border-mixin#)

- [Elements](https://docs.automaticcss.com/3.0/mixins/border-mixin#)

- [Flexbox](https://docs.automaticcss.com/3.0/mixins/border-mixin#)

- [Forms](https://docs.automaticcss.com/3.0/mixins/border-mixin#)

- [Functions](https://docs.automaticcss.com/3.0/mixins/border-mixin#)

- [Fundamentals](https://docs.automaticcss.com/3.0/mixins/border-mixin#)

- [Grids](https://docs.automaticcss.com/3.0/mixins/border-mixin#)

- [Icons](https://docs.automaticcss.com/3.0/mixins/border-mixin#)

- [Layout](https://docs.automaticcss.com/3.0/mixins/border-mixin#)

- [Masks](https://docs.automaticcss.com/3.0/mixins/border-mixin#)

- [Mixins](https://docs.automaticcss.com/3.0/mixins/border-mixin#)

  - [Clickable Parent](https://docs.automaticcss.com/3.0/mixins/clickable-parent)
  - [Focus Parent](https://docs.automaticcss.com/3.0/mixins/focus-parent)
  - [Card Container Mixin](https://docs.automaticcss.com/3.0/mixins/card-container-mixin)
  - [Button Mixins](https://docs.automaticcss.com/3.0/mixins/button-mixins)
  - [Auto Grid Mixin](https://docs.automaticcss.com/3.0/mixins/auto-grid-mixin)
  - [Border Mixin](https://docs.automaticcss.com/3.0/mixins/border-mixin)
  - [Breakpoint Mixins](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins)
  - [Centering Mixin](https://docs.automaticcss.com/3.0/mixins/centering-mixin)
  - [Content Grid Mixin](https://docs.automaticcss.com/3.0/mixins/content-grid-mixin)
  - [Gradient Fades](https://docs.automaticcss.com/3.0/mixins/gradient-fades)
  - [Heading & Text Style Mixins](https://docs.automaticcss.com/3.0/mixins/heading-text-style-mixins)
  - [Icon Mixin](https://docs.automaticcss.com/3.0/mixins/icon-mixin)
  - [Line Clamp Utilities](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities)
  - [Texture & Overlay Mixins](https://docs.automaticcss.com/3.0/mixins/texture-overlay-mixins)
  - [What are Mixins?](https://docs.automaticcss.com/3.0/mixins/what-are-mixins)
- [Overlays](https://docs.automaticcss.com/3.0/mixins/border-mixin#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/mixins/border-mixin#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/mixins/border-mixin#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/mixins/border-mixin#)

- [Spacing](https://docs.automaticcss.com/3.0/mixins/border-mixin#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/mixins/border-mixin#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/mixins/border-mixin#)


- [Home page](https://docs.automaticcss.com/)
- Mixins
- Border Mixin

Version: 3.x

# Border Mixin

**Note:** Functions and mixins are designed for use in the Custom SCSS area of the Automatic.css dashboard. They will not work in the builder inputs or builder CSS.

The border mixin can be used to add the global border style to any element via a custom selector. It has a few arguments that will customize its output.

```php
@include border($style, $position, $radius);
```

For this mixin, `$style` is automatically set to the main border style of the site; `$position` is automatically set to `null`, which outputs no position, which defaults to adding borders to all sides; and `$radius` defaults to the website’s default radius, `var(--radius)`.

Given the defaults, the `border()` mixin can be used out of the box without passing any arguments:

```css
.my-element {
  @include border();
}
```

This will add the global border style to `.my-element`.

Here’s an example where each argument is customized:

```css
.my-element {
  @include border(light, block-start, var(--radius-l));
}
```

This will add the light border style to the top of the element (block-start) with a large radius.

If you want to customize one of the arguments while leaving the others as default, you can call the argument by name:

```css
.my-element {
  @include border($radius: no);
}
```

This adds the global border style code, but leaves out the radius declaration.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Auto Grid Mixin](https://docs.automaticcss.com/3.0/mixins/auto-grid-mixin) [Next\\
\\
Breakpoint Mixins](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.