[Skip to main content](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling)

- [4.x](https://docs.automaticcss.com/accessibility/global-focus-styling)
- [3.x](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#)

  - [Clickable Parent](https://docs.automaticcss.com/3.0/accessibility/clickable-parent)
  - [Focus Classes](https://docs.automaticcss.com/3.0/accessibility/focus-classes)
  - [Global Focus Styling](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling)
  - [Hidden Accessible Class](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class)
  - [Focus Parent](https://docs.automaticcss.com/3.0/accessibility/focus-parent)
  - [Reduce Motion](https://docs.automaticcss.com/3.0/accessibility/reduce-motion)
- [Backgrounds](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#)

- [Cards](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#)

- [Colors](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#)

- [Columns](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#)

- [Dimension](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#)

- [Elements](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#)

- [Flexbox](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#)

- [Forms](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#)

- [Functions](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#)

- [Fundamentals](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#)

- [Grids](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#)

- [Icons](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#)

- [Layout](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#)

- [Masks](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#)

- [Mixins](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#)

- [Overlays](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#)

- [Spacing](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#)


- [Home page](https://docs.automaticcss.com/)
- Accessibility
- Global Focus Styling

Version: 3.x

On this page

# Global Focus Styling

Focus styling is when an element’s style is changed on [focus](https://developer.mozilla.org/en-US/docs/Web/CSS/:focus) (when the user interacts with the element via keyboard, click, etc.). It’s a vital accessibility feature so users know which particular clickable element they’re interacting with.

Websites don’t have focus styling by default – the developer must add it. Or, in this case, a tool like Automatic.css adds it for you (yet another thing you don’t have to remember!).

## Customizing Focus Styling [​](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling\#customizing-focus-styling "Direct link to Customizing Focus Styling")

![ACSS Focus Styling Panel](https://docs.automaticcss.com/assets/images/CleanShot-2023-08-15-at-09.34.12@2x-1024x487-76bb16b256e606f0bfd861d08bad77a5.webp)

You can customize your site’s focus styling in the ACSS Additional Styling panel under Accessibility.

### Focus Style [​](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling\#focus-style "Direct link to Focus Style")

Choose between Outline or Shadow. Outline uses the CSS [outline](https://developer.mozilla.org/en-US/docs/Web/CSS/outline) property. Shadow uses the [Box Shadow](https://developer.mozilla.org/en-US/docs/Web/CSS/box-shadow) property.

The advantage of `outline` is the ability to offset the focus ring from the element in focus. The advantage of the `box-shadow` method is that the box shadow will follow curves of elements being focused (where `outline` will put a square around rounded elements in many browsers).

### Focus Color [​](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling\#focus-color "Direct link to Focus Color")

You can choose any color for your focus color. The default is your website’s action color.

Remember that you can change the focus color of individual elements using [focus classes](https://docs.automaticcss.com/3.0/accessibility/focus-classes).

### Focus Width [​](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling\#focus-width "Direct link to Focus Width")

This setting allows you to control the thickness of the focus indicator. Rem units are a good choice here.

### Focus Offset [​](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling\#focus-offset "Direct link to Focus Offset")

This setting is only available when the outline focus style is chosen. It allows you to control the amount of offset – the gap between the focus indicator and the element being focused.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Focus Classes](https://docs.automaticcss.com/3.0/accessibility/focus-classes) [Next\\
\\
Hidden Accessible Class](https://docs.automaticcss.com/3.0/accessibility/hidden-accessible-class)

- [Customizing Focus Styling](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#customizing-focus-styling)
  - [Focus Style](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#focus-style)
  - [Focus Color](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#focus-color)
  - [Focus Width](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#focus-width)
  - [Focus Offset](https://docs.automaticcss.com/3.0/accessibility/global-focus-styling#focus-offset)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.