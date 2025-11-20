[Skip to main content](https://docs.automaticcss.com/3.0/buttons-links/button-classes#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/buttons-links/button-classes)

- [4.x](https://docs.automaticcss.com/buttons-links/button-classes)
- [3.x](https://docs.automaticcss.com/3.0/buttons-links/button-classes)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/buttons-links/button-classes#)

- [Backgrounds](https://docs.automaticcss.com/3.0/buttons-links/button-classes#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/buttons-links/button-classes#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/buttons-links/button-classes#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/buttons-links/button-classes#)

  - [Buttons & Links](https://docs.automaticcss.com/3.0/buttons-links/buttons)
  - [Button Classes](https://docs.automaticcss.com/3.0/buttons-links/button-classes)
  - [Button Variables](https://docs.automaticcss.com/3.0/buttons-links/button-variables)
  - [Outline Buttons](https://docs.automaticcss.com/3.0/buttons-links/outline-buttons)
  - [Transition](https://docs.automaticcss.com/3.0/buttons-links/transition)
  - [Link Styling](https://docs.automaticcss.com/3.0/buttons-links/links)
  - [Button Mixins](https://docs.automaticcss.com/3.0/buttons-links/button-mixins)
  - [Button Recipes](https://docs.automaticcss.com/3.0/buttons-links/button-recipes)
  - [External Link Indication](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication)
  - [Gradient Outline Buttons](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons)
  - [Auto Button Styling & Exclusions](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions)
- [Cards](https://docs.automaticcss.com/3.0/buttons-links/button-classes#)

- [Colors](https://docs.automaticcss.com/3.0/buttons-links/button-classes#)

- [Columns](https://docs.automaticcss.com/3.0/buttons-links/button-classes#)

- [Dimension](https://docs.automaticcss.com/3.0/buttons-links/button-classes#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/buttons-links/button-classes#)

- [Elements](https://docs.automaticcss.com/3.0/buttons-links/button-classes#)

- [Flexbox](https://docs.automaticcss.com/3.0/buttons-links/button-classes#)

- [Forms](https://docs.automaticcss.com/3.0/buttons-links/button-classes#)

- [Functions](https://docs.automaticcss.com/3.0/buttons-links/button-classes#)

- [Fundamentals](https://docs.automaticcss.com/3.0/buttons-links/button-classes#)

- [Grids](https://docs.automaticcss.com/3.0/buttons-links/button-classes#)

- [Icons](https://docs.automaticcss.com/3.0/buttons-links/button-classes#)

- [Layout](https://docs.automaticcss.com/3.0/buttons-links/button-classes#)

- [Masks](https://docs.automaticcss.com/3.0/buttons-links/button-classes#)

- [Mixins](https://docs.automaticcss.com/3.0/buttons-links/button-classes#)

- [Overlays](https://docs.automaticcss.com/3.0/buttons-links/button-classes#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/buttons-links/button-classes#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/buttons-links/button-classes#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/buttons-links/button-classes#)

- [Spacing](https://docs.automaticcss.com/3.0/buttons-links/button-classes#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/buttons-links/button-classes#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/buttons-links/button-classes#)


- [Home page](https://docs.automaticcss.com/)
- Buttons & Links
- Button Classes

Version: 3.x

On this page

# Button Classes

With Automatic.css, you can quickly turn any link (`<a>`), navigation button (`<a>`), or literal `<button>` into a styled button with utility classes.

Every color set in the ACSS dashboard has a corresponding button style with both solid and outline variants and each button style can be customized.

## Note: Abbreviated Naming Convention [​](https://docs.automaticcss.com/3.0/buttons-links/button-classes\#note-abbreviated-naming-convention "Direct link to Note: Abbreviated Naming Convention")

Only a few classes in ACSS use abbreviations for the name. Buttons are one of them. Instead of writing .button, the naming convention for all button classes is `.btn--`.

## Solid Button Classes [​](https://docs.automaticcss.com/3.0/buttons-links/button-classes\#solid-button-classes "Direct link to Solid Button Classes")

To add a solid button, add a link or button element to the page and then add the class `.btn--primary`. The link or button is now styled according to the settings you’ve chosen for your website’s primary button.

You can do the same with any of the other colors (secondary, tertiary, accent, base, neutral). For most buttons, we recommend using the primary family as this should map to your website’s primary color.

## Light and Dark Button Variants [​](https://docs.automaticcss.com/3.0/buttons-links/button-classes\#light-and-dark-button-variants "Direct link to Light and Dark Button Variants")

Every button style also has light and dark variants. These are useful for when your button color is clashing with the background of the container. Light and dark variants can be activated/deactivated from the button options in ACSS:

![Light and Dark Button Variants Option](https://docs.automaticcss.com/assets/images/buttons-light-dark-1024x1024-2f9caaf65805b3c198745170a179b5dc.webp)

These are applied with classes using the syntax `.btn--{color}-{variant}`.

For example, `.btn--primary-light` would give you light variant of the primary button style. You do not and should not combine these classes with the main button style class. Use them independently.

## Outline Button Classes [​](https://docs.automaticcss.com/3.0/buttons-links/button-classes\#outline-button-classes "Direct link to Outline Button Classes")

A popular alternative to solid buttons are outline buttons. An outline button has a transparent background and colored border.

Creating outline buttons with ACSS is easy. First, add the button class for the desired color to your link or button (e.g. `.btn--primary`). Now, add a second class `.btn--outline`.

The existence of the `.btn--outline` class swaps the style of your button to the outline variant of the chosen color.

You can customize the styling of your outline buttons in the ACSS dashboard. And yes, `.btn--outline` is compatible with the light and dark variants as well.

## Button Size Classes [​](https://docs.automaticcss.com/3.0/buttons-links/button-classes\#button-size-classes "Direct link to Button Size Classes")

Sometimes you want smaller or larger buttons depending on the placement of the button on the page. This is easy to achieve with ACSS using button size classes.

As with most things in ACSS, button classes use “t-shirt sizes” (xs, s, m, l, xl, xxl), so they’re easy to remember.

If you want a large button, add the class `.btn--l` to your link or button. Add `.btn--s` if you want a small button, and so on.

## Wrap-Up [​](https://docs.automaticcss.com/3.0/buttons-links/button-classes\#wrap-up "Direct link to Wrap-Up")

By mixing and matching various button classes, you can achieve exactly what you want in seconds. For example, if I want a small outline button that uses my site’s action color, it would look like this:

`.btn--primary``.btn--outline``.btn--s`

Remember, the order the classes are applied to an element doesn’t matter.

**Related:** [Auto Button Styling and Styling Exclusions](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions)

Last updated on **Nov 17, 2025**

[Previous\\
\\
Buttons & Links](https://docs.automaticcss.com/3.0/buttons-links/buttons) [Next\\
\\
Button Variables](https://docs.automaticcss.com/3.0/buttons-links/button-variables)

- [Note: Abbreviated Naming Convention](https://docs.automaticcss.com/3.0/buttons-links/button-classes#note-abbreviated-naming-convention)
- [Solid Button Classes](https://docs.automaticcss.com/3.0/buttons-links/button-classes#solid-button-classes)
- [Light and Dark Button Variants](https://docs.automaticcss.com/3.0/buttons-links/button-classes#light-and-dark-button-variants)
- [Outline Button Classes](https://docs.automaticcss.com/3.0/buttons-links/button-classes#outline-button-classes)
- [Button Size Classes](https://docs.automaticcss.com/3.0/buttons-links/button-classes#button-size-classes)
- [Wrap-Up](https://docs.automaticcss.com/3.0/buttons-links/button-classes#wrap-up)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.