[Skip to main content](https://docs.automaticcss.com/3.0/buttons-links/links#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/buttons-links/links)

- [4.x](https://docs.automaticcss.com/buttons-links/links)
- [3.x](https://docs.automaticcss.com/3.0/buttons-links/links)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/buttons-links/links#)

- [Backgrounds](https://docs.automaticcss.com/3.0/buttons-links/links#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/buttons-links/links#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/buttons-links/links#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/buttons-links/links#)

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
- [Cards](https://docs.automaticcss.com/3.0/buttons-links/links#)

- [Colors](https://docs.automaticcss.com/3.0/buttons-links/links#)

- [Columns](https://docs.automaticcss.com/3.0/buttons-links/links#)

- [Dimension](https://docs.automaticcss.com/3.0/buttons-links/links#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/buttons-links/links#)

- [Elements](https://docs.automaticcss.com/3.0/buttons-links/links#)

- [Flexbox](https://docs.automaticcss.com/3.0/buttons-links/links#)

- [Forms](https://docs.automaticcss.com/3.0/buttons-links/links#)

- [Functions](https://docs.automaticcss.com/3.0/buttons-links/links#)

- [Fundamentals](https://docs.automaticcss.com/3.0/buttons-links/links#)

- [Grids](https://docs.automaticcss.com/3.0/buttons-links/links#)

- [Icons](https://docs.automaticcss.com/3.0/buttons-links/links#)

- [Layout](https://docs.automaticcss.com/3.0/buttons-links/links#)

- [Masks](https://docs.automaticcss.com/3.0/buttons-links/links#)

- [Mixins](https://docs.automaticcss.com/3.0/buttons-links/links#)

- [Overlays](https://docs.automaticcss.com/3.0/buttons-links/links#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/buttons-links/links#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/buttons-links/links#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/buttons-links/links#)

- [Spacing](https://docs.automaticcss.com/3.0/buttons-links/links#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/buttons-links/links#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/buttons-links/links#)


- [Home page](https://docs.automaticcss.com/)
- Buttons & Links
- Link Styling

Version: 3.x

On this page

# Link Styling

Aside from default button styling, setting default link styling for your site is important.

![ACSS Link Styling Panel](https://docs.automaticcss.com/assets/images/link-style-panel-3f01e18a30b0fba21c7a1db51b416791.webp)

ACSS Link Styling Panel

This panel controls the default styling of all\* text links across your site.

**Note:** Link color and styling can still be changed granularly using `.link--{color}` classes.

## Link Decoration Color & Link Utilities [​](https://docs.automaticcss.com/3.0/buttons-links/links\#link-decoration-color--link-utilities "Direct link to Link Decoration Color & Link Utilities")

In some cases, you may want your global link decoration color to take precedence at all times. In other cases, you might want your link decoration color to match the color of the link.

If you want your link utility classes to color your link decoration the same as the link color, enable the “Sync Link & Decoration Color (Link Classes)” option.

Link Decoration Option

## Link Style Exclusions [​](https://docs.automaticcss.com/3.0/buttons-links/links\#link-style-exclusions "Direct link to Link Style Exclusions")

Since default link styling is broad, you often want to exclude areas from receiving the default link styles. Headers and footers are common areas where you may not want default styles influencing your links.

If you need to exclude certain areas of your site from receiving default link styling, turn on the “Add Link Default Exclusions” feature in the dashboard.

ACSS Link Style Exclusions Panel

When this feature is on, a `textarea` will appear, allowing you to define rules for the exclusion.

An example would be `header a`, which will exclude all links in your header. You can also do `footer a` to exclude all links in your footer.

This input accepts multiple rules as long as you separate them by comma.

**Note:** Wrap the entire statement in quotes to ensure that everything is parsed properly and applied to the `:not` correctly.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Transition](https://docs.automaticcss.com/3.0/buttons-links/transition) [Next\\
\\
Button Mixins](https://docs.automaticcss.com/3.0/buttons-links/button-mixins)

- [Link Decoration Color & Link Utilities](https://docs.automaticcss.com/3.0/buttons-links/links#link-decoration-color--link-utilities)
- [Link Style Exclusions](https://docs.automaticcss.com/3.0/buttons-links/links#link-style-exclusions)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.