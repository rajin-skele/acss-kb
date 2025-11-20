[Skip to main content](https://docs.automaticcss.com/3.0/elements/ribbons#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/elements/ribbons)

- [4.x](https://docs.automaticcss.com/elements/ribbons)
- [3.x](https://docs.automaticcss.com/3.0/elements/ribbons)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/elements/ribbons#)

- [Backgrounds](https://docs.automaticcss.com/3.0/elements/ribbons#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/elements/ribbons#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/elements/ribbons#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/elements/ribbons#)

- [Cards](https://docs.automaticcss.com/3.0/elements/ribbons#)

- [Colors](https://docs.automaticcss.com/3.0/elements/ribbons#)

- [Columns](https://docs.automaticcss.com/3.0/elements/ribbons#)

- [Dimension](https://docs.automaticcss.com/3.0/elements/ribbons#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/elements/ribbons#)

- [Elements](https://docs.automaticcss.com/3.0/elements/ribbons#)

  - [Ribbons](https://docs.automaticcss.com/3.0/elements/ribbons)
- [Flexbox](https://docs.automaticcss.com/3.0/elements/ribbons#)

- [Forms](https://docs.automaticcss.com/3.0/elements/ribbons#)

- [Functions](https://docs.automaticcss.com/3.0/elements/ribbons#)

- [Fundamentals](https://docs.automaticcss.com/3.0/elements/ribbons#)

- [Grids](https://docs.automaticcss.com/3.0/elements/ribbons#)

- [Icons](https://docs.automaticcss.com/3.0/elements/ribbons#)

- [Layout](https://docs.automaticcss.com/3.0/elements/ribbons#)

- [Masks](https://docs.automaticcss.com/3.0/elements/ribbons#)

- [Mixins](https://docs.automaticcss.com/3.0/elements/ribbons#)

- [Overlays](https://docs.automaticcss.com/3.0/elements/ribbons#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/elements/ribbons#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/elements/ribbons#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/elements/ribbons#)

- [Spacing](https://docs.automaticcss.com/3.0/elements/ribbons#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/elements/ribbons#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/elements/ribbons#)


- [Home page](https://docs.automaticcss.com/)
- Elements
- Ribbons

Version: 3.x

On this page

# Ribbons

[ACSS 2.4: Easy Custom Corner Ribbons - YouTube](https://www.youtube.com/watch?v=Pw4-kMv0MIw&embeds_referring_euri=https%3A%2F%2Fautomaticcss.com%2F)

Ribbon classes, variables, and data attributes are helpful utilities for quickly adding corner ribbons (and potentially other types of ribbons in the future) to elements on your site.

Ribbons are commonly used to visually mark specific types of elements, like cards, with additional information. For example, an “On sale” ribbon can mark e-commerce items as currently on sale.

## Adding Your First Ribbon [​](https://docs.automaticcss.com/3.0/elements/ribbons\#adding-your-first-ribbon "Direct link to Adding Your First Ribbon")

It’s easy to add a ribbon to any container.

1. Set `position: relative;` and `overflow: hidden;` on the container you want to add the ribbon to (this won’t be necessary once Firefox supports `:has()`.
2. Add a text element to the container. This will be the text of your ribbon.
3. Add the class `.ribbon` to your text element to activate the ribbon functionality.
4. Add a ribbon position class (e.g. `.ribbon--top-right` or `.ribbon--top-left`) to your text element to position the ribbon.

That’s it! You’ve added your first ribbon.

## Customizing Your Ribbon [​](https://docs.automaticcss.com/3.0/elements/ribbons\#customizing-your-ribbon "Direct link to Customizing Your Ribbon")

You can customize ribbon styles three ways:

1. Globally
2. Contextually
3. Individually

Customization is done via the following locally scoped variables:

- `--ribbon-offset`
- `--ribbon-width`
- `--ribbon-padding`
- `--ribbon-background-color`
- `--ribbon-text-color`
- `--ribbon-text-size`
- `--ribbon-shadow`

For reference, the default values for these are as follows:

- Offset: -2rem
- Width: 30rem
- Padding: .5em 1em
- Background Color: var(–action)
- Text Color: var(–white)
- Text Size: var(–text-s)
- Shadow: 0 5px 10px var(–shade-trans-10);

To style a ribbon contextually, create a custom modifier class to identify it and then set its styling via locally scoped variables. You only need to add the variables you want to change. So if you like all the default ribbon styling but want to change the background color, text color, and shadow, you only need to alter those three variables:

```css
.ribbon--sale {
    --ribbon-background-color: var(--primary);
    --ribbon-text-color: var(--primary-ultra-light);
    --ribbon-shadow: 0 0 30px -3px var(--primary-ultra-dark-trans-20);
}
```

When adding your new “sale” ribbon, you’ll want to add the standard `.ribbon` class and your new `.ribbon--sale` class. This is the standard for how modifier classes work. One class adds base styling, and the modifier modifies the style.

## Dynamic Ribbons [​](https://docs.automaticcss.com/3.0/elements/ribbons\#dynamic-ribbons "Direct link to Dynamic Ribbons")

Sometimes you need Ribbons that are added, styled, and positioned based on dynamic data. This is easily doable with ACSS ribbons.

To get started, add your text element along with the base `.ribbon` class. Instead of using static text, insert dynamic data from a custom field.

To position the ribbon, use our preconfigured data attribute. Add `data-ribbon-position` to your element and then use one of the positioning values:

- top-right
- top-left

You can use your own custom data attribute to dynamically style the ribbon based on custom field values or some other parameter. Follow the same process that you would follow when creating a custom ribbon class.

Here’s an example of our “on sale” ribbon styled using data attributes:

```css
[data-ribbon-style="sale"] {
    --ribbon-background-color: var(--primary);
    --ribbon-text-color: var(--primary-ultra-light);
    --ribbon-shadow: 0 0 30px -3px var(--primary-ultra-dark-trans-20);
}
```

You can create as many ribbon styles as you want and then trigger which one gets used by dynamically passing the style name to the data attribute value.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Visibility Classes](https://docs.automaticcss.com/3.0/display-visibility/visibility-classes) [Next\\
\\
“Flex Grids” (Flexbox Grids)](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids)

- [Adding Your First Ribbon](https://docs.automaticcss.com/3.0/elements/ribbons#adding-your-first-ribbon)
- [Customizing Your Ribbon](https://docs.automaticcss.com/3.0/elements/ribbons#customizing-your-ribbon)
- [Dynamic Ribbons](https://docs.automaticcss.com/3.0/elements/ribbons#dynamic-ribbons)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.