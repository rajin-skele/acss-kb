[Skip to main content](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system)

- [4.x](https://docs.automaticcss.com/borders-dividers/global-divider-system)
- [3.x](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#)

- [Backgrounds](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#)

  - [Global Border System](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system)
  - [Global Divider System](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system)
  - [Inverted Radius Framework](https://docs.automaticcss.com/3.0/borders-dividers/inverted-radius-framework)
- [Builder Configuration](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#)

- [Cards](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#)

- [Colors](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#)

- [Columns](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#)

- [Dimension](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#)

- [Elements](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#)

- [Flexbox](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#)

- [Forms](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#)

- [Functions](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#)

- [Fundamentals](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#)

- [Grids](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#)

- [Icons](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#)

- [Layout](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#)

- [Masks](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#)

- [Mixins](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#)

- [Overlays](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#)

- [Spacing](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#)


- [Home page](https://docs.automaticcss.com/)
- Borders & Dividers
- Global Divider System

Version: 3.x

On this page

# Global Divider System

Dividers in web design are elements of design that tend to be consistent throughout an entire website. For this reason, ACSS features a global divider system to establish:

- Global Divider Inline Size
- Global Divider Size
- Global Divider Style (Literal)
- Global Divider Color (Light Version)
- Global Divider Color (Dark Version)
- Global Divider Gap
- Global Divider Style (Combined)

Let’s take a look at how all this comes together and gets used throughout your website.

## Global Divider Style [​](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system\#global-divider-style "Direct link to Global Divider Style")

**What you need to know:** Use `var(--divider)` whenever you need to reference your global divider style.

It’s uncommon to use different divider styles throughout a website. Therefore, we should have a single divider token that stores our primary radius value.

ACSS uses `var(--divider)` for this, a token that is designed to be used with the CSS `border` property, like this:

```css
.accent-heading {
    border-block-end: var(--divider);
}
```

The color of your divider is dependent on whether you used the light or dark divider color in the dashboard for your primary style, but you can always call the alternate version by using the color specific tokens:

```css
.accent-heading {
    border-block-end: var(--divider-dark);
}
```

Of course, that applies the divider style, but creating the effect of a divider requires spacing between elements. This spacing is mapped to `var(--divider-gap)`. You can use this token however you see fit as there are many ways to achieve the spacing required for dividers.

In some cases, you might want to use a pseudo element without the use of the border property. In these cases, you can use the divider tokens by themselves, like this:

```css
.heading::after {
    content: '';
    position: absolute;
    inline-size: var(--divider-inline-size);
    height: var(--divider-size);
    background-color: var(--divider-color-dark);
}
```

Just note: If you don’t use the border property, you won’t be able to apply `var(--divider-style)` to achieve border style variations like dashed, dotted, etc.

## Divider Classes [​](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system\#divider-classes "Direct link to Divider Classes")

ACSS 3.0 introduces three divider classes:

- `.divider-top`
- `.divider-bottom`
- `.divider--all`

`.divider-top` will apply your global divider style to the top of an element, along with your desired gap.

`.divider-bottom` will apply your global divider style to the bottom of an element, along with your desired gap.

`.divider--all` is a programmatic utility class that will apply dividers and even gaps between all direct children of a parent element.

Note: This technique uses programmatic margin rather than gap to ensure the technique works in block-level elements. For this reason, if your parent container is using flexbox/grid and gap, you should set gap to “0” to ensure that spacing is consistent.

## Altering Divider Instances [​](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system\#altering-divider-instances "Direct link to Altering Divider Instances")

Whether you’re using variables or classes, you can re-map values on unique divider instances by redefining the value of the tokens locally.

For example, let’s say you use `.divider-bottom` to add a bottom divider to an element. But, for this one particular instance, you want to set a custom color. To do this, simply redefine the value of `var(--divider)`. Just make sure you’re using other divider tokens where possible to keep various styles hooked into the global divider system.

```css
#unique-element {
    --divider: var(--divider-size) var(--divider-style) var(--accent);
}
```

In the above example, `var(--accent)` is a custom color being used in place of the normal divider color. By using `var(--divider-size)` and `var(--divider-style)`, you’re able to keep those aspects of the divider hooked into the global divider system.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Global Border System](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system) [Next\\
\\
Inverted Radius Framework](https://docs.automaticcss.com/3.0/borders-dividers/inverted-radius-framework)

- [Global Divider Style](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#global-divider-style)
- [Divider Classes](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#divider-classes)
- [Altering Divider Instances](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system#altering-divider-instances)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.