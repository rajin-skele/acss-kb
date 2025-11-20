[Skip to main content](https://docs.automaticcss.com/3.0/mixins/focus-parent#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/mixins/focus-parent)

- [4.x](https://docs.automaticcss.com/mixins/focus-parent)
- [3.x](https://docs.automaticcss.com/3.0/mixins/focus-parent)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/mixins/focus-parent#)

- [Backgrounds](https://docs.automaticcss.com/3.0/mixins/focus-parent#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/mixins/focus-parent#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/mixins/focus-parent#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/mixins/focus-parent#)

- [Cards](https://docs.automaticcss.com/3.0/mixins/focus-parent#)

- [Colors](https://docs.automaticcss.com/3.0/mixins/focus-parent#)

- [Columns](https://docs.automaticcss.com/3.0/mixins/focus-parent#)

- [Dimension](https://docs.automaticcss.com/3.0/mixins/focus-parent#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/mixins/focus-parent#)

- [Elements](https://docs.automaticcss.com/3.0/mixins/focus-parent#)

- [Flexbox](https://docs.automaticcss.com/3.0/mixins/focus-parent#)

- [Forms](https://docs.automaticcss.com/3.0/mixins/focus-parent#)

- [Functions](https://docs.automaticcss.com/3.0/mixins/focus-parent#)

- [Fundamentals](https://docs.automaticcss.com/3.0/mixins/focus-parent#)

- [Grids](https://docs.automaticcss.com/3.0/mixins/focus-parent#)

- [Icons](https://docs.automaticcss.com/3.0/mixins/focus-parent#)

- [Layout](https://docs.automaticcss.com/3.0/mixins/focus-parent#)

- [Masks](https://docs.automaticcss.com/3.0/mixins/focus-parent#)

- [Mixins](https://docs.automaticcss.com/3.0/mixins/focus-parent#)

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
- [Overlays](https://docs.automaticcss.com/3.0/mixins/focus-parent#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/mixins/focus-parent#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/mixins/focus-parent#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/mixins/focus-parent#)

- [Spacing](https://docs.automaticcss.com/3.0/mixins/focus-parent#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/mixins/focus-parent#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/mixins/focus-parent#)


- [Home page](https://docs.automaticcss.com/)
- Mixins
- Focus Parent

Version: 3.x

On this page

# Focus Parent

**Note:** Functions and mixins are designed for use in the Custom SCSS area of the Automatic.css dashboard. They will not work in the builder inputs or builder CSS.

Where [clickable parent](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) extends the clickable area of a link to cover an entire content group, focus parent alters the focus behavior of that content group. In other words, the focus-parent technique also allows your entire clickable element to be focusable.

## The Focus Parent Utility class [​](https://docs.automaticcss.com/3.0/mixins/focus-parent\#the-focus-parent-utility-class "Direct link to The Focus Parent Utility class")

If you want the entire element to be focusable, you need to alter the focus behavior of the parent and child elements. You must remove focus from the clickable item and then apply focus to the parent element. This is done using `:focus` and `:focus-within` styling.

Again, you don’t need to know the technical details. You only need to know how to use the provided utilities.

`.focus-parent--shadow` and `.focus-parent--outline` are your options in this situation. Both will do what you want but with slightly different behavior.

`.focus-parent--shadow` applies focus to the parent using a box shadow style and `.focus-parent--outline` will apply focus to the parent using an offset outline style. Both classes will remove focus from the link within the content group.

There’s no right or wrong here. It’s user preference.

All you need to do is apply the class to the parent element (the same element you set to position relative).

![Applying .focus-parent--shadow to the parent element](https://docs.automaticcss.com/assets/images/focus-parent-1ebc75fa158a57577f62cf8327361738.webp)

## The Focus Parent Mixin [​](https://docs.automaticcss.com/3.0/mixins/focus-parent\#the-focus-parent-mixin "Direct link to The Focus Parent Mixin")

Much like the Clickable Parent mixin, the Focus Parent mixin allows you to manipulate the focus styling of a BEM class so you don’t have to litter utility classes everywhere.

Using our example above, here’s what the execution looks like:

```css
.clickable-card {
    position: relative;
    @include focus-parent(shadow);
}

.clickable-card__heading a {
    @include clickable-parent;
}
```

As with the utility class, your options are “shadow” or “outline.”

## Focus Parent in Bricks Builder With BEM Classes [​](https://docs.automaticcss.com/3.0/mixins/focus-parent\#focus-parent-in-bricks-builder-with-bem-classes "Direct link to Focus Parent in Bricks Builder With BEM Classes")

If you need to assign focus-parent to a custom class in Bricks Builder without using SCSS, you can use this code snippet on the parent element class:

```css
%root%:focus-within :focus {
    outline: none;
    box-shadow: none;
}

%root%:focus-within {
    box-shadow: 0 0 0 var(--focus-width) var(--focus-color);
}
```

The first instruction removes the focus styles from focusable children, and the second instruction adds a box-shadow focus style to the parent element.

You could optionally use the outline style by replacing the second instruction with this:

```css
%root%:focus-within {
    outline: var(--focus-width) solid var(--focus-color);
    outline-offset: var(--focus-offset);
}
```

Whether you use the box-shadow or outline focus style depends on the situation and the effect you’re trying to achieve.

Also, if you want to use custom values for the tokens on a given element, you can redefine them on the parent element’s root selector:

```css
%root% {
    --focus-width: [new-value];
    --focus-color: [new-value];
}
```

Let us know if you have any questions!

Last updated on **Nov 17, 2025**

[Previous\\
\\
Clickable Parent](https://docs.automaticcss.com/3.0/mixins/clickable-parent) [Next\\
\\
Card Container Mixin](https://docs.automaticcss.com/3.0/mixins/card-container-mixin)

- [The Focus Parent Utility class](https://docs.automaticcss.com/3.0/mixins/focus-parent#the-focus-parent-utility-class)
- [The Focus Parent Mixin](https://docs.automaticcss.com/3.0/mixins/focus-parent#the-focus-parent-mixin)
- [Focus Parent in Bricks Builder With BEM Classes](https://docs.automaticcss.com/3.0/mixins/focus-parent#focus-parent-in-bricks-builder-with-bem-classes)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.