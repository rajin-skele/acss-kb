[Skip to main content](https://docs.automaticcss.com/recipes#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[4.x](https://docs.automaticcss.com/recipes)

- [4.x](https://docs.automaticcss.com/recipes)
- [3.x](https://docs.automaticcss.com/3.0/recipes)

Search````

- [Welcome](https://docs.automaticcss.com/)
- [Getting Started](https://docs.automaticcss.com/recipes#)

- [Accessibility](https://docs.automaticcss.com/recipes#)

- [Backgrounds](https://docs.automaticcss.com/recipes#)

- [Borders & Dividers](https://docs.automaticcss.com/recipes#)

- [Builder Configuration](https://docs.automaticcss.com/recipes#)

- [Buttons & Links](https://docs.automaticcss.com/recipes#)

- [Cards](https://docs.automaticcss.com/recipes#)

- [Colors](https://docs.automaticcss.com/recipes#)

- [Columns](https://docs.automaticcss.com/recipes#)

- [Dimension](https://docs.automaticcss.com/recipes#)

- [Display & Visibility](https://docs.automaticcss.com/recipes#)

- [Elements](https://docs.automaticcss.com/recipes#)

- [Flexbox](https://docs.automaticcss.com/recipes#)

- [Forms](https://docs.automaticcss.com/recipes#)

- [Functions](https://docs.automaticcss.com/recipes#)

- [Fundamentals](https://docs.automaticcss.com/recipes#)

- [Grids](https://docs.automaticcss.com/recipes#)

- [Icons](https://docs.automaticcss.com/recipes#)

- [Layout](https://docs.automaticcss.com/recipes#)

- [Masks](https://docs.automaticcss.com/recipes#)

- [Mixins](https://docs.automaticcss.com/recipes#)

- [Overlays](https://docs.automaticcss.com/recipes#)

- [Position & Z-index](https://docs.automaticcss.com/recipes#)

- [Recipes](https://docs.automaticcss.com/recipes)

  - [Card Container Recipe](https://docs.automaticcss.com/recipes/card-container-recipe)
  - [Button Recipes](https://docs.automaticcss.com/recipes/button-recipes)
  - [Accessibility Recipes](https://docs.automaticcss.com/recipes/accessibility-recipes)
  - [Border Radius Recipes](https://docs.automaticcss.com/recipes/border-radius-recipes)
  - [Color Recipes](https://docs.automaticcss.com/recipes/color-recipes)
  - [Column Recipes](https://docs.automaticcss.com/recipes/column-recipes)
  - [Content Grid Recipe](https://docs.automaticcss.com/recipes/content-grid-recipe)
  - [Custom Property Recipes](https://docs.automaticcss.com/recipes/custom-property-recipes)
  - [Divider Recipes](https://docs.automaticcss.com/recipes/divider-recipes)
  - [Flex Recipes](https://docs.automaticcss.com/recipes/flex-recipes)
  - [Gradient Fades](https://docs.automaticcss.com/recipes/gradient-fades)
  - [Grid Recipes](https://docs.automaticcss.com/recipes/grid-recipes)
  - [Ipsum Recipes](https://docs.automaticcss.com/recipes/ipsum-recipes)
  - [Javascript Recipes](https://docs.automaticcss.com/recipes/javascript-recipes)
  - [List Recipes](https://docs.automaticcss.com/recipes/list-recipes)
  - [Media Query Recipes](https://docs.automaticcss.com/recipes/media-query-recipes)
  - [Overlap Recipes](https://docs.automaticcss.com/recipes/overlap-recipes)
  - [Query Loop Recipes](https://docs.automaticcss.com/recipes/query-loop-recipes)
  - [Text Recipes](https://docs.automaticcss.com/recipes/text-recipes)
- [Shadow & Filters](https://docs.automaticcss.com/recipes#)

- [Spacing](https://docs.automaticcss.com/recipes#)

- [Textures & Overlays](https://docs.automaticcss.com/textures-overlays)
- [Typography](https://docs.automaticcss.com/recipes#)

- [Workflow enhancements](https://docs.automaticcss.com/recipes#)


- [Home page](https://docs.automaticcss.com/)
- Recipes

Version: 4.x

On this page

# Introduction to Recipes

Recipes are a new feature in ACSS v3.0. They’re a very powerful new part of our [variable expansion and validation system](https://docs.automaticcss.com/workflow-enhancements/variable-expansion-validation).

## What’s a Recipe? [​](https://docs.automaticcss.com/recipes\#whats-a-recipe "Direct link to What’s a Recipe?")

A Recipe is a block of CSS that you can use wherever needed. It works similar to how a [SCSS mixin](https://docs.automaticcss.com/mixins/what-are-mixins) works, but instead of just referencing the block of CSS, the Recipe functionality fully exposes the underlying code.

For example, let’s say you want to turn a big block of paragraphs into a multi-column layout. In ACSS, you could do this with our [Columns utilities](https://docs.automaticcss.com/columns/css-columns). The downside is that you need to use utility classes, which aren’t always appropriate.

Columns functionality is not something that can be mapped to a CSS variable, so there was no other option for creating columns without writing the CSS yourself, prior to Recipes.

With Recipes, you simply open the rich text element that houses your paragraphs, create a class if you want to assign the Recipe to a class, and then type “@” plus the name of the recipe:

![ACSS recipe](https://docs.automaticcss.com/assets/images/acss-recipe-4670109e2c78d93737b9b3c47ba786e5.webp)

Calling a Recipe in ACSS

Close the line with “;” just as you normally would and the Recipe will appear instantly:

Expanded version of a Recipe in ACSS

Some recipes are very simple and some are complex. It just depends on the utility that you happen to be expanding.

## Using Recipes in Input Fields [​](https://docs.automaticcss.com/recipes\#using-recipes-in-input-fields "Direct link to Using Recipes in Input Fields")

Some Recipes are simply the exposed value of a specific variable and can be used as single values in input fields. For example, you can expose all the partials for a color with the Recipe “`@[color-name]-clr`.”

Let’s say you want to create a custom transparency or use a tweaked version of an existing color within the ACSS system. Prior to 3.0, you’d have to write your own HSL string manually using [color partials](https://docs.automaticcss.com/colors/palette-setup):

```css
hsl(var(--primary-h) var(--primary-s) var(--primary-l) / 1)
```

But, with ACSS Recipes, all you have to type is “`@primary-clr.`“

Once you type `@primary-clr` and hit Enter, the Recipe instantly expands into the full HSL string. Now you can simply change the transparency value, any of the H, S, or L values, or even calc part of the HSL.

Since the HSL uses variable partials, whatever part of the string you don’t edit remains fully hooked into the ACSS system for maximum maintainability.

## Recipes & Stylesheet Efficiency [​](https://docs.automaticcss.com/recipes\#recipes--stylesheet-efficiency "Direct link to Recipes & Stylesheet Efficiency")

For users who want to turn off sets of utility classes, Recipes can be a great way to continue accessing the functionality of those utilities on a case-by-case basis.

Using our example above, you could turn off “Columns” classes in ACSS, which removes all the columns utilities from the stylesheet (making your stylesheet lighter). If you need columns on your project, you cans simply use `@columns` to get the functionality wherever its needed without having to load all the columns utilities.

## The future of Recipes [​](https://docs.automaticcss.com/recipes\#the-future-of-recipes "Direct link to The future of Recipes")

ACSS 3.0 ships with some initial Recipes for popular non-variable-driven utilities ( [columns](https://docs.automaticcss.com/columns/css-columns), [masonry](https://docs.automaticcss.com/columns/masonry-layouts), [clickable parent](https://docs.automaticcss.com/accessibility/clickable-parent), [focus parent](https://docs.automaticcss.com/accessibility/focus-parent), [flex-grid](https://docs.automaticcss.com/flexbox/flex-grids-flexbox-grids), color expansion, and more). We’ll quickly expand Recipes functionality to all utilities that will provide great value to the user.

In addition to pre-configured Recipes provided by the framework, we have plans to allow for custom Recipes and Recipe-sharing. You’ll be able to write and save your own Recipes and import/export those recipes between sites. You can also share Recipes or groups of Recipes with other users (in the future).

Recipes introduce a big leap forward in workflow efficiency that we’re proud to bring to the ACSS ecosystem.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Z-Index Classes](https://docs.automaticcss.com/position-zindex/z-index-classes) [Next\\
\\
Card Container Recipe](https://docs.automaticcss.com/recipes/card-container-recipe)

- [What’s a Recipe?](https://docs.automaticcss.com/recipes#whats-a-recipe)
- [Using Recipes in Input Fields](https://docs.automaticcss.com/recipes#using-recipes-in-input-fields)
- [Recipes & Stylesheet Efficiency](https://docs.automaticcss.com/recipes#recipes--stylesheet-efficiency)
- [The future of Recipes](https://docs.automaticcss.com/recipes#the-future-of-recipes)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.