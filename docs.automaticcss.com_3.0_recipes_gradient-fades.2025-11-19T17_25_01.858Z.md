[Skip to main content](https://docs.automaticcss.com/3.0/recipes/gradient-fades#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/recipes/gradient-fades)

- [4.x](https://docs.automaticcss.com/recipes/gradient-fades)
- [3.x](https://docs.automaticcss.com/3.0/recipes/gradient-fades)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/recipes/gradient-fades#)

- [Backgrounds](https://docs.automaticcss.com/3.0/recipes/gradient-fades#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/recipes/gradient-fades#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/recipes/gradient-fades#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/recipes/gradient-fades#)

- [Cards](https://docs.automaticcss.com/3.0/recipes/gradient-fades#)

- [Colors](https://docs.automaticcss.com/3.0/recipes/gradient-fades#)

- [Columns](https://docs.automaticcss.com/3.0/recipes/gradient-fades#)

- [Dimension](https://docs.automaticcss.com/3.0/recipes/gradient-fades#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/recipes/gradient-fades#)

- [Elements](https://docs.automaticcss.com/3.0/recipes/gradient-fades#)

- [Flexbox](https://docs.automaticcss.com/3.0/recipes/gradient-fades#)

- [Forms](https://docs.automaticcss.com/3.0/recipes/gradient-fades#)

- [Functions](https://docs.automaticcss.com/3.0/recipes/gradient-fades#)

- [Fundamentals](https://docs.automaticcss.com/3.0/recipes/gradient-fades#)

- [Grids](https://docs.automaticcss.com/3.0/recipes/gradient-fades#)

- [Icons](https://docs.automaticcss.com/3.0/recipes/gradient-fades#)

- [Layout](https://docs.automaticcss.com/3.0/recipes/gradient-fades#)

- [Masks](https://docs.automaticcss.com/3.0/recipes/gradient-fades#)

- [Mixins](https://docs.automaticcss.com/3.0/recipes/gradient-fades#)

- [Overlays](https://docs.automaticcss.com/3.0/recipes/gradient-fades#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/recipes/gradient-fades#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

  - [Card Container Recipe](https://docs.automaticcss.com/3.0/recipes/card-container-recipe)
  - [Button Recipes](https://docs.automaticcss.com/3.0/recipes/button-recipes)
  - [Accessibility Recipes](https://docs.automaticcss.com/3.0/recipes/accessibility-recipes)
  - [Border Radius Recipes](https://docs.automaticcss.com/3.0/recipes/border-radius-recipes)
  - [Color Recipes](https://docs.automaticcss.com/3.0/recipes/color-recipes)
  - [Column Recipes](https://docs.automaticcss.com/3.0/recipes/column-recipes)
  - [Content Grid Recipe](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe)
  - [Custom Property Recipes](https://docs.automaticcss.com/3.0/recipes/custom-property-recipes)
  - [Divider Recipes](https://docs.automaticcss.com/3.0/recipes/divider-recipes)
  - [Flex Recipes](https://docs.automaticcss.com/3.0/recipes/flex-recipes)
  - [Gradient Fades](https://docs.automaticcss.com/3.0/recipes/gradient-fades)
  - [Grid Recipes](https://docs.automaticcss.com/3.0/recipes/grid-recipes)
  - [Ipsum Recipes](https://docs.automaticcss.com/3.0/recipes/ipsum-recipes)
  - [Javascript Recipes](https://docs.automaticcss.com/3.0/recipes/javascript-recipes)
  - [List Recipes](https://docs.automaticcss.com/3.0/recipes/list-recipes)
  - [Media Query Recipes](https://docs.automaticcss.com/3.0/recipes/media-query-recipes)
  - [Overlap Recipes](https://docs.automaticcss.com/3.0/recipes/overlap-recipes)
  - [Query Loop Recipes](https://docs.automaticcss.com/3.0/recipes/query-loop-recipes)
  - [Text Recipes](https://docs.automaticcss.com/3.0/recipes/text-recipes)
- [Setup](https://docs.automaticcss.com/3.0/recipes/gradient-fades#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/recipes/gradient-fades#)

- [Spacing](https://docs.automaticcss.com/3.0/recipes/gradient-fades#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/recipes/gradient-fades#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/recipes/gradient-fades#)


- [Home page](https://docs.automaticcss.com/)
- [Recipes](https://docs.automaticcss.com/3.0/recipes)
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

## Getting Started [​](https://docs.automaticcss.com/3.0/recipes/gradient-fades\#getting-started "Direct link to Getting Started")

The fade effect can be applied with **fade utility classes**, the **fade() mixin**, or **fade recipes**.

If you want to use the utility classes, make sure they’re activated in **Options > Utility Classes > Fade Classes**.

The recipe and mixin() are available at all times, even when the utility classes are deactivated.

## Fade Utility Classes [​](https://docs.automaticcss.com/3.0/recipes/gradient-fades\#fade-utility-classes "Direct link to Fade Utility Classes")

Apply classes using the syntax `.fade--{axis}`. The accepted axis extensions are: `block`, `inline`, `top`, `right`, `bottom`, `left`.

“Block” fades out both sides of the block axis. “Inline” fades out both sides of the inline access. The others do exactly what you’d expect them to do.

Once applied, you can adjust the fade amount using a locally scoped variable `--fade-amount`, either on a custom class or at the ID level.

```scss
.foo {
    --fade-amount: 35%;
}
```

## Fade Mixin [​](https://docs.automaticcss.com/3.0/recipes/gradient-fades\#fade-mixin "Direct link to Fade Mixin")

The fade mixin works in the custom SCSS area of the ACSS dashboard. Choose and element and `@include fade($axis, $amount)`.

```scss
.foo {
    @include fade(block, 35%);
}
```

The `$amount` argument is not required. It will default to 25%.

## Fade Recipes [​](https://docs.automaticcss.com/3.0/recipes/gradient-fades\#fade-recipes "Direct link to Fade Recipes")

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
Flex Recipes](https://docs.automaticcss.com/3.0/recipes/flex-recipes) [Next\\
\\
Grid Recipes](https://docs.automaticcss.com/3.0/recipes/grid-recipes)

- [Getting Started](https://docs.automaticcss.com/3.0/recipes/gradient-fades#getting-started)
- [Fade Utility Classes](https://docs.automaticcss.com/3.0/recipes/gradient-fades#fade-utility-classes)
- [Fade Mixin](https://docs.automaticcss.com/3.0/recipes/gradient-fades#fade-mixin)
- [Fade Recipes](https://docs.automaticcss.com/3.0/recipes/gradient-fades#fade-recipes)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.