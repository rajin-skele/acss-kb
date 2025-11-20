[Skip to main content](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes)

- [4.x](https://docs.automaticcss.com/shadow-filters/box-shadow-classes)
- [3.x](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes#)

- [Backgrounds](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes#)

- [Cards](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes#)

- [Colors](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes#)

- [Columns](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes#)

- [Dimension](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes#)

- [Elements](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes#)

- [Flexbox](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes#)

- [Forms](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes#)

- [Functions](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes#)

- [Fundamentals](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes#)

- [Grids](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes#)

- [Icons](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes#)

- [Layout](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes#)

- [Masks](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes#)

- [Mixins](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes#)

- [Overlays](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes#)

  - [Box Shadow Classes](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes)
- [Spacing](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes#)


- [Home page](https://docs.automaticcss.com/)
- Shadow & Filters
- Box Shadow Classes

Version: 3.x

On this page

# Box Shadow Classes

Users can set three custom box-shadows in Automatic.css via the Box Shadows panel in “Additional Styling.” These box shadows can be applied with utility classes as well as variables.

## Defining Box Shadows [​](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes\#defining-box-shadows "Direct link to Defining Box Shadows")

All three box shadows have default styles, but you can customize them by Going to Additional Styling > Box Shadows.

![Box Shadow Styling Panel](https://docs.automaticcss.com/assets/images/box-shadow-styling-667c09869a8ce98abd52ca0481867990.webp)

Box Shadow Styling Panel

By default, the utilities for Box Shadow are:

- `.box-shadow--m`
- `.box-shadow--l`
- `.box-shadow--xl`
- `var(--box-shadow-m)`
- `var(--box-shadow-l)`
- `var(--box-shadow-xl)`

Box Shadows don’t necessarily have to be customized based on size. They can be customized based on anything (like color or even contextual use). In these cases, you may want to rename them using the “name” field.

Using a custom name will rename all the classes and variables to the name of your Box Shadow, but the `box-shadow--` prefix will be retained.

For example, if you name your shadow, “primary,” your utilities for that shadow will be:

- `.box-shadow--primary`
- `var(--box-shadow-primary)`

For the value field, you can use any valid box-shadow value including compound box shadows. Make sure you omit the semi-colon.

It may be helpful to use a [box shadow generator](https://box-shadow.dev/) if you don’t know how to write the values yourself.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Link Classes](https://docs.automaticcss.com/3.0/setup/link-classes) [Next\\
\\
Padding Classes](https://docs.automaticcss.com/3.0/spacing/padding-classes)

- [Defining Box Shadows](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes#defining-box-shadows)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.