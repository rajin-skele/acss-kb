[Skip to main content](https://docs.automaticcss.com/3.0/mixins/button-mixins#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/mixins/button-mixins)

- [4.x](https://docs.automaticcss.com/mixins/button-mixins)
- [3.x](https://docs.automaticcss.com/3.0/mixins/button-mixins)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/mixins/button-mixins#)

- [Backgrounds](https://docs.automaticcss.com/3.0/mixins/button-mixins#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/mixins/button-mixins#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/mixins/button-mixins#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/mixins/button-mixins#)

- [Cards](https://docs.automaticcss.com/3.0/mixins/button-mixins#)

- [Colors](https://docs.automaticcss.com/3.0/mixins/button-mixins#)

- [Columns](https://docs.automaticcss.com/3.0/mixins/button-mixins#)

- [Dimension](https://docs.automaticcss.com/3.0/mixins/button-mixins#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/mixins/button-mixins#)

- [Elements](https://docs.automaticcss.com/3.0/mixins/button-mixins#)

- [Flexbox](https://docs.automaticcss.com/3.0/mixins/button-mixins#)

- [Forms](https://docs.automaticcss.com/3.0/mixins/button-mixins#)

- [Functions](https://docs.automaticcss.com/3.0/mixins/button-mixins#)

- [Fundamentals](https://docs.automaticcss.com/3.0/mixins/button-mixins#)

- [Grids](https://docs.automaticcss.com/3.0/mixins/button-mixins#)

- [Icons](https://docs.automaticcss.com/3.0/mixins/button-mixins#)

- [Layout](https://docs.automaticcss.com/3.0/mixins/button-mixins#)

- [Masks](https://docs.automaticcss.com/3.0/mixins/button-mixins#)

- [Mixins](https://docs.automaticcss.com/3.0/mixins/button-mixins#)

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
- [Overlays](https://docs.automaticcss.com/3.0/mixins/button-mixins#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/mixins/button-mixins#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/mixins/button-mixins#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/mixins/button-mixins#)

- [Spacing](https://docs.automaticcss.com/3.0/mixins/button-mixins#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/mixins/button-mixins#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/mixins/button-mixins#)


- [Home page](https://docs.automaticcss.com/)
- Mixins
- Button Mixins

Version: 3.x

On this page

# Button Mixins

**Note:** Functions and mixins are designed for use in the Custom SCSS area of the Automatic.css dashboard. They will not work in the builder inputs or builder CSS.

It’s common to use 3rd party plugins on WordPress websites or run into scenarios where you need to apply button styling to specific elements that you can’t necessary apply a button class to.

Some of these plugins, like e-commerce plugins, form plugins, etc. contain buttons that need to match the style of all your other buttons. This is a perfect use case for a button mixin.

Note: Button mixins are part of ACSS’ SCSS structure, so they can’t be used in regular CSS fields. You’ll need to use the mixin in the Custom SCSS area of the ACSS dashboard.

## `btn()` [​](https://docs.automaticcss.com/3.0/mixins/button-mixins\#btn "Direct link to btn")

The main button mixin in ACSS is the `btn()` mixin. This mixin allows you to attach any ACSS button style to any link/button element you’d like. You can use it like this:

```css
.target-button-element {   @include btn(primary); }
```

The above code will make `.target-button-element` exactly match your website’s primary button style.

### Available Styles [​](https://docs.automaticcss.com/3.0/mixins/button-mixins\#available-styles "Direct link to Available Styles")

You can replace “primary” in the above example with any valid ACSS button style:

- primary
- primary-light
- primary-dark
- primary.btn–outline
- primary-light.btn–outline
- primary-dark.btn–outline
- secondary
- secondary-light
- secondary-dark
- secondary.btn–outline
- secondary-light.btn–outline
- secondary-dark.btn–outline
- tertiary
- tertiary-light
- tertiary-dark
- tertiary.btn–outline
- tertiary-light.btn–outline
- tertiary-dark.btn–outline
- accent
- accent-light
- accent-dark
- accent.btn–outline
- accent-light.btn–outline
- accent-dark.btn–outline
- base
- base-light
- base-dark
- base.btn–outline
- base-light.btn–outline
- base-dark.btn–outline
- neutral
- neutral-light
- neutral-dark
- neutral.btn–outline
- neutral-light.btn–outline
- neutral-dark.btn–outline

Note: To use the `.btn--outline` versions, you’ll need to wrap the entire style name in quotes, like this:

```css
.target-button-element {   @include btn("primary.btn--outline"); }
```

## Dealing With Specificity Issues [​](https://docs.automaticcss.com/3.0/mixins/button-mixins\#dealing-with-specificity-issues "Direct link to Dealing With Specificity Issues")

In the above example, `.target-button-element` could be an element that already has styles applied to it. If these styles contain greater specificity than your CSS instructions, or are placed in a stylesheet that comes after ACSS’ custom CSS, the mixin won’t work unless you increase specificity.

One way you can increase specificity without actually altering HTML is to double-reference the selector, like this:

```css
.target-button-element.target-button-element {   @include btn("primary.btn--outline"); }
```

Another way you can increase specificity is to use a page builder’s html/body/main ID (if one exists) to start your CSS declaration. For example, Bricks uses an ID on their main tag, so you can use it to increase specificity without altering HTML, like this:

```css
#brx-content .target-button-element {   @include btn("primary.btn--outline"); }
```

If the mixin isn’t working for some reason, or is partially working, you’ll need to calculate the specificity of the default styles you’re trying to override, and then produce higher specificity with your mixin targeting.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Card Container Mixin](https://docs.automaticcss.com/3.0/mixins/card-container-mixin) [Next\\
\\
Auto Grid Mixin](https://docs.automaticcss.com/3.0/mixins/auto-grid-mixin)

- [`btn()`](https://docs.automaticcss.com/3.0/mixins/button-mixins#btn)
  - [Available Styles](https://docs.automaticcss.com/3.0/mixins/button-mixins#available-styles)
- [Dealing With Specificity Issues](https://docs.automaticcss.com/3.0/mixins/button-mixins#dealing-with-specificity-issues)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.