[Skip to main content](https://docs.automaticcss.com/3.0/accessibility/focus-classes#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/accessibility/focus-classes)

- [4.x](https://docs.automaticcss.com/accessibility/focus-classes)
- [3.x](https://docs.automaticcss.com/3.0/accessibility/focus-classes)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/accessibility/focus-classes#)

  - [Clickable Parent](https://docs.automaticcss.com/3.0/accessibility/clickable-parent)
  - [Focus Classes](https://docs.automaticcss.com/3.0/accessibility/focus-classes)
  - [Global Focus Styling](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling)
  - [Hidden Accessible Class](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class)
  - [Focus Parent](https://docs.automaticcss.com/3.0/accessibility/focus-parent)
  - [Reduce Motion](https://docs.automaticcss.com/3.0/accessibility/reduce-motion)
- [Backgrounds](https://docs.automaticcss.com/3.0/accessibility/focus-classes#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/accessibility/focus-classes#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/accessibility/focus-classes#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/accessibility/focus-classes#)

- [Cards](https://docs.automaticcss.com/3.0/accessibility/focus-classes#)

- [Colors](https://docs.automaticcss.com/3.0/accessibility/focus-classes#)

- [Columns](https://docs.automaticcss.com/3.0/accessibility/focus-classes#)

- [Dimension](https://docs.automaticcss.com/3.0/accessibility/focus-classes#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/accessibility/focus-classes#)

- [Elements](https://docs.automaticcss.com/3.0/accessibility/focus-classes#)

- [Flexbox](https://docs.automaticcss.com/3.0/accessibility/focus-classes#)

- [Forms](https://docs.automaticcss.com/3.0/accessibility/focus-classes#)

- [Functions](https://docs.automaticcss.com/3.0/accessibility/focus-classes#)

- [Fundamentals](https://docs.automaticcss.com/3.0/accessibility/focus-classes#)

- [Grids](https://docs.automaticcss.com/3.0/accessibility/focus-classes#)

- [Icons](https://docs.automaticcss.com/3.0/accessibility/focus-classes#)

- [Layout](https://docs.automaticcss.com/3.0/accessibility/focus-classes#)

- [Masks](https://docs.automaticcss.com/3.0/accessibility/focus-classes#)

- [Mixins](https://docs.automaticcss.com/3.0/accessibility/focus-classes#)

- [Overlays](https://docs.automaticcss.com/3.0/accessibility/focus-classes#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/accessibility/focus-classes#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/accessibility/focus-classes#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/accessibility/focus-classes#)

- [Spacing](https://docs.automaticcss.com/3.0/accessibility/focus-classes#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/accessibility/focus-classes#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/accessibility/focus-classes#)


- [Home page](https://docs.automaticcss.com/)
- Accessibility
- Focus Classes

Version: 3.x

On this page

# Focus Classes

Focus styling is the styling of the visual indication of focused elements like links and buttons. Automatic.css provides unprecedented control over focus styling both globally and locally.

## Default/Global Focus Styling [​](https://docs.automaticcss.com/3.0/accessibility/focus-classes\#defaultglobal-focus-styling "Direct link to Default/Global Focus Styling")

Navigate to Additional Styling > Accessibility.

![Focus Styling Panel](<Base64-Image-Removed>)

Focus Styling Panel

Your options for controlling global/default focus styling are:

- **Focus Style:** Choose between outline or box-shadow.
- **Focus Color:** Set the color of the focus indication using a color token.
- **Focus Width:** Set the thickness of the focus indication
- **Focus Offset:** Set the offset (gap) between the indicator and the element (only applicable when “outline” style is chosen).

The choice between outline and box-shadow is a personal one. Each options has different pros and cons, though outline is generally used which is why it’s the default option.

## Changing Focus Color on the Fly [​](https://docs.automaticcss.com/3.0/accessibility/focus-classes\#changing-focus-color-on-the-fly "Direct link to Changing Focus Color on the Fly")

The default focus color is not always appropriate. For example, if your focus color and background color are the same, focus can’t be seen. This creates an accessibility problem.

You can change the focus color of elements in any box (and all children) using focus classes. They use the syntax `.focus--[color]` with all active colors and shades as options.

Additionally, since all focus styling uses the local variable `--focus-color`, you can simply assign a new value to `--focus-color` anywhere to change the color on the fly.

## Focus Parent [​](https://docs.automaticcss.com/3.0/accessibility/focus-classes\#focus-parent "Direct link to Focus Parent")

When using the [clickable-parent](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) technique, you can also optionally set focus on the parent using the `.focus-parent` utility class. As the name describes, this moves focus from the child link element to the parent element for better visual effect and accessibility accuracy.

You can learn more about this feature by reading the [Focus Parent documentation](https://docs.automaticcss.com/3.0/accessibility/focus-parent).

Last updated on **Nov 17, 2025**

[Previous\\
\\
Clickable Parent](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Next\\
\\
Global Focus Styling](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling)

- [Default/Global Focus Styling](https://docs.automaticcss.com/3.0/accessibility/focus-classes#defaultglobal-focus-styling)
- [Changing Focus Color on the Fly](https://docs.automaticcss.com/3.0/accessibility/focus-classes#changing-focus-color-on-the-fly)
- [Focus Parent](https://docs.automaticcss.com/3.0/accessibility/focus-classes#focus-parent)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.