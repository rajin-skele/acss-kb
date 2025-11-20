[Skip to main content](https://docs.automaticcss.com/3.0/mixins/gradient-fades#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/mixins/gradient-fades)

- [4.x](https://docs.automaticcss.com/mixins/gradient-fades)
- [3.x](https://docs.automaticcss.com/3.0/mixins/gradient-fades)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/mixins/gradient-fades#)

- [Backgrounds](https://docs.automaticcss.com/3.0/mixins/gradient-fades#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/mixins/gradient-fades#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/mixins/gradient-fades#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/mixins/gradient-fades#)

- [Cards](https://docs.automaticcss.com/3.0/mixins/gradient-fades#)

- [Colors](https://docs.automaticcss.com/3.0/mixins/gradient-fades#)

- [Columns](https://docs.automaticcss.com/3.0/mixins/gradient-fades#)

- [Dimension](https://docs.automaticcss.com/3.0/mixins/gradient-fades#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/mixins/gradient-fades#)

- [Elements](https://docs.automaticcss.com/3.0/mixins/gradient-fades#)

- [Flexbox](https://docs.automaticcss.com/3.0/mixins/gradient-fades#)

- [Forms](https://docs.automaticcss.com/3.0/mixins/gradient-fades#)

- [Functions](https://docs.automaticcss.com/3.0/mixins/gradient-fades#)

- [Fundamentals](https://docs.automaticcss.com/3.0/mixins/gradient-fades#)

- [Grids](https://docs.automaticcss.com/3.0/mixins/gradient-fades#)

- [Icons](https://docs.automaticcss.com/3.0/mixins/gradient-fades#)

- [Layout](https://docs.automaticcss.com/3.0/mixins/gradient-fades#)

- [Masks](https://docs.automaticcss.com/3.0/mixins/gradient-fades#)

- [Mixins](https://docs.automaticcss.com/3.0/mixins/gradient-fades#)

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
- [Overlays](https://docs.automaticcss.com/3.0/mixins/gradient-fades#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/mixins/gradient-fades#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/mixins/gradient-fades#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/mixins/gradient-fades#)

- [Spacing](https://docs.automaticcss.com/3.0/mixins/gradient-fades#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/mixins/gradient-fades#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/mixins/gradient-fades#)


- [Home page](https://docs.automaticcss.com/)
- Mixins
- Gradient Fades

Version: 3.x

On this page

# Gradient Fades

**Note:** Functions and mixins are designed for use in the Custom SCSS area of the Automatic.css dashboard. They will not work in the builder inputs or builder CSS.

It’s common to need to fade out content into the background. And in an ideal world, you don’t want to have to match the fade color effect with the background color. Rather, you want the fade out to work regardless of color choices, background textures, etc.

This is precisely what ACSS’ Gradient Fades feature handles for you. You can see an example of this in the [Frames](https://getframes.io/) layout, [Hero Barcelona](https://getframes.io/layouts/hero-barcelona/).

Note: If you don’t have a Frames license, you should definitely [get one here](https://getframes.io/pricing/).

![Gradient Fades](https://docs.automaticcss.com/assets/images/gradient-fades-5d5652b986ad105d45e0f37b9e3d5aa2.webp)

As you can see in the above example, the images appear to fade into the background of the section. This is accomplished with ACSS’ fade utilities.

## Getting Started [​](https://docs.automaticcss.com/3.0/mixins/gradient-fades\#getting-started "Direct link to Getting Started")

The fade effect can be applied with **fade utility classes**, the **fade() mixin**, or **fade recipes**.

If you want to use the utility classes, make sure they’re activated in **Options > Utility Classes > Fade Classes**.

The recipe and mixin() are available at all times, even when the utility classes are deactivated.

## Fade Utility Classes [​](https://docs.automaticcss.com/3.0/mixins/gradient-fades\#fade-utility-classes "Direct link to Fade Utility Classes")

Apply classes using the syntax `.fade--{axis}`. The accepted axis extensions are: `block`, `inline`, `top`, `right`, `bottom`, `left`.

“Block” fades out both sides of the block axis. “Inline” fades out both sides of the inline access. The others do exactly what you’d expect them to do.

Once applied, you can adjust the fade amount using a locally scoped variable `--fade-amount`, either on a custom class or at the ID level.

```scss
.foo {
    --fade-amount: 35%;
}
```

## Fade Mixin [​](https://docs.automaticcss.com/3.0/mixins/gradient-fades\#fade-mixin "Direct link to Fade Mixin")

The fade mixin works in the custom SCSS area of the ACSS dashboard. Choose and element and `@include fade($axis, $amount)`.

```scss
.foo {
    @include fade(block, 35%);
}
```

The `$amount` argument is not required. It will default to 25%.

## Fade Recipes [​](https://docs.automaticcss.com/3.0/mixins/gradient-fades\#fade-recipes "Direct link to Fade Recipes")

Each axis option has an associated recipe. The following will expand the fade out code:

- `@fade-block;`
- `@fade-inline;`
- `@fade-top;`
- `@fade-right;`
- `@fade-bottom;`
- `@fade-left;`

Remember that you can’t paste these recipe strings. They’ll only expand when the semicolon on the end is actually typed.

That’s it, have fun!

Last updated on **Nov 17, 2025**

[Previous\\
\\
Content Grid Mixin](https://docs.automaticcss.com/3.0/mixins/content-grid-mixin) [Next\\
\\
Heading & Text Style Mixins](https://docs.automaticcss.com/3.0/mixins/heading-text-style-mixins)

- [Getting Started](https://docs.automaticcss.com/3.0/mixins/gradient-fades#getting-started)
- [Fade Utility Classes](https://docs.automaticcss.com/3.0/mixins/gradient-fades#fade-utility-classes)
- [Fade Mixin](https://docs.automaticcss.com/3.0/mixins/gradient-fades#fade-mixin)
- [Fade Recipes](https://docs.automaticcss.com/3.0/mixins/gradient-fades#fade-recipes)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.