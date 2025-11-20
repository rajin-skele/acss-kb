[Skip to main content](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/recipes/overlap-recipes)

- [4.x](https://docs.automaticcss.com/recipes/overlap-recipes)
- [3.x](https://docs.automaticcss.com/3.0/recipes/overlap-recipes)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#)

- [Backgrounds](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#)

- [Cards](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#)

- [Colors](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#)

- [Columns](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#)

- [Dimension](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#)

- [Elements](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#)

- [Flexbox](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#)

- [Forms](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#)

- [Functions](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#)

- [Fundamentals](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#)

- [Grids](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#)

- [Icons](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#)

- [Layout](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#)

- [Masks](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#)

- [Mixins](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#)

- [Overlays](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#)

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
- [Setup](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#)

- [Spacing](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#)


- [Home page](https://docs.automaticcss.com/)
- [Recipes](https://docs.automaticcss.com/3.0/recipes)
- Overlap Recipes

Version: 3.x

On this page

# Overlap Recipes

Overlap recipes allow you to quickly create two different types of overlap effects in your design.

## Benefits & Compatibilities [​](https://docs.automaticcss.com/3.0/recipes/overlap-recipes\#benefits--compatibilities "Direct link to Benefits & Compatibilities")

Traditional overlap techniques all have various pros and cons. The technique deployed with the `@overlap` recipe has far more upsides than any other technique and a smaller list of cons.

- Can be applied to classes or IDs.
- Can be manipulated per-instance separately from the class application.
- Supports background color, background image, and background patterns.
- Supports all background attachments, sizes, repeats, etc. including fixed backgrounds.
- Supports an overlay color including gradient overlays.
- Supports masks, clip paths, and custom border radii.
- Supports background styles on the same container.

## `@overlap;` [​](https://docs.automaticcss.com/3.0/recipes/overlap-recipes\#overlap "Direct link to overlap")

![Overlap](https://docs.automaticcss.com/assets/images/overlap-43d46a441327f6939e2d262b6b823207.webp)

Overlap

`@overlap` is a simple recipe for adding an overlap effect to any box with some unique benefits. The overlap is effectively a background-type style that extends from the top of the box to a stopping point prior to the bottom of the box. The stopping point is user-editable.

## `@overlap-alt;` [​](https://docs.automaticcss.com/3.0/recipes/overlap-recipes\#overlap-alt "Direct link to overlap-alt")

Overlap-alt example

`@overlap-alt` deploys a background to the adjacent sibling box with the overlap extending up into the target box.

## Native Properties for Customization [​](https://docs.automaticcss.com/3.0/recipes/overlap-recipes\#native-properties-for-customization "Direct link to Native Properties for Customization")

The following variables / custom properties are available for immediate customization when using the recipe:

- –background: Sets the background using any valid shorthand background value.
- –foreground: Sets the foreground color of the adjacent content group (headings and paragraphs by default).
- –overlap-amount: Sets the amount of overlap.
- –overlay: Sets the overlay color or gradient.

## Background Images and Patterns [​](https://docs.automaticcss.com/3.0/recipes/overlap-recipes\#background-images-and-patterns "Direct link to Background Images and Patterns")

Any valid [shorthand background property](https://developer.mozilla.org/en-US/docs/Web/CSS/background) value will work with the `--background` variable. This means you can use images and patterns as your overlap effect. You can also declare an overlay for your background using the `--overlay` property.

```css
--background: url(/wp-content/uploads/geometric-leaves.webp) top / 200px repeat;
```

## Customizing the Overlay [​](https://docs.automaticcss.com/3.0/recipes/overlap-recipes\#customizing-the-overlay "Direct link to Customizing the Overlay")

By default, the overlay is set to transparent. To create a uniform overlay, replace both instances of “transparent” with the same transparent color:

```css
--overlay: linear-gradient(var(--black-trans-10), var(--black-trans-10));
```

To create a gradient overlay, set two different values:

```css
--overlay: linear-gradient(var(--primary-trans-30), var(--secondary-trans-30));
```

You can use any valid linear gradient, but maintaining the linear-gradient value is required for the overlay to work.

## Border Radius [​](https://docs.automaticcss.com/3.0/recipes/overlap-recipes\#border-radius "Direct link to Border Radius")

You can use border radius on your overlap effect by adding border-radius to the pseudo element.

```css
%root% + *::before {
    border-radius: 0 150px 0 0;
}
```

## Masks & Clip Paths [​](https://docs.automaticcss.com/3.0/recipes/overlap-recipes\#masks--clip-paths "Direct link to Masks & Clip Paths")

You can create fancier overlap/divider techniques with the use of masks and clip paths.

Clip path divider overlap

In the above example, we’re using a clip path to create an angled divider overlap effect. You can apply masks and clip paths to the pseudo element:

```css
%root% + *::before {
    clip-path: polygon(0 10%, 100% 0, 100% 100%, 0% 100%);
}
```

Many other possibilities are available depending on your level of skill, so feel free to play and experiment with this recipe!

Last updated on **Nov 17, 2025**

[Previous\\
\\
Media Query Recipes](https://docs.automaticcss.com/3.0/recipes/media-query-recipes) [Next\\
\\
Query Loop Recipes](https://docs.automaticcss.com/3.0/recipes/query-loop-recipes)

- [Benefits & Compatibilities](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#benefits--compatibilities)
- [`@overlap;`](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#overlap)
- [`@overlap-alt;`](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#overlap-alt)
- [Native Properties for Customization](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#native-properties-for-customization)
- [Background Images and Patterns](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#background-images-and-patterns)
- [Customizing the Overlay](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#customizing-the-overlay)
- [Border Radius](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#border-radius)
- [Masks & Clip Paths](https://docs.automaticcss.com/3.0/recipes/overlap-recipes#masks--clip-paths)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.