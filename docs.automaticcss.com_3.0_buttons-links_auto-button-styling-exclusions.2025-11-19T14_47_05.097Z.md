[Skip to main content](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions)

- [4.x](https://docs.automaticcss.com/buttons-links/auto-button-styling-exclusions)
- [3.x](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions#)

- [Backgrounds](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions#)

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
- [Cards](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions#)

- [Colors](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions#)

- [Columns](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions#)

- [Dimension](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions#)

- [Elements](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions#)

- [Flexbox](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions#)

- [Forms](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions#)

- [Functions](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions#)

- [Fundamentals](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions#)

- [Grids](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions#)

- [Icons](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions#)

- [Layout](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions#)

- [Masks](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions#)

- [Mixins](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions#)

- [Overlays](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions#)

- [Spacing](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions#)


- [Home page](https://docs.automaticcss.com/)
- Buttons & Links
- Auto Button Styling & Exclusions

Version: 3.x

# Auto Button Styling & Exclusions

ACSS automatically applies all _default_ button styles and the button framework to any class that starts with `.btn--`. This makes it easy for you to create custom buttons while maintaining shared defaults and it also applies defaults to third party buttons.

In some cases, however, third party tools may use the same `.btn--` syntax, causing styles to be applied automatically even when they aren’t desirable. ACSS provides a pathway for excluding any selectors from receiving button styles. Just navigate to **Buttons & Links > Options > Additional Options**:

![Button Exclude Selectors Option](https://docs.automaticcss.com/assets/images/buttons-exclude-1024x1024-44a40d298d6fd064ccb70f331c72a313.webp)

List any selectors here, separated by a comma. For example, if `.btn--third-party-example` is getting styling and you don’t want it to, add it to the input field as `.btn--third-party-example`. If you need to do more than one, it would look like this:

```css
.btn--third-party-example, .btn--another, .btn--yet-another
```

Once a selector is listed here, you’ll notice that ACSS completely ignores it and does not apply any button styling whatsoever.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Gradient Outline Buttons](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons) [Next\\
\\
Card Framework](https://docs.automaticcss.com/3.0/cards/card-framework)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.