[Skip to main content](https://docs.automaticcss.com/3.0/colors/semantic-colors#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-white.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/colors/semantic-colors)

- [4.x](https://docs.automaticcss.com/colors/semantic-colors)
- [3.x](https://docs.automaticcss.com/3.0/colors/semantic-colors)

Search

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/accessibility/clickable-parent)

- [Backgrounds](https://docs.automaticcss.com/3.0/backgrounds/background-color-classes)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system)

- [Builder Configuration](https://docs.automaticcss.com/3.0/builder-configuration/how-to-setup-acss-with-bricks-builder)

- [Buttons & Links](https://docs.automaticcss.com/3.0/buttons-links/buttons)

- [Cards](https://docs.automaticcss.com/3.0/cards/card-framework)

- [Colors](https://docs.automaticcss.com/3.0/colors/semantic-colors)

  - [Semantic Colors](https://docs.automaticcss.com/3.0/colors/semantic-colors)
  - [Palette Setup](https://docs.automaticcss.com/3.0/colors/palette-setup)
  - [Color Scheme (Dark Mode)](https://docs.automaticcss.com/3.0/colors/color-scheme-dark-mode)
  - [Background & Text Assignments](https://docs.automaticcss.com/3.0/colors/background-text-assignments)
  - [Automatic Color Relationships](https://docs.automaticcss.com/3.0/colors/automatic-color-relationships)
  - [Selection Styling](https://docs.automaticcss.com/3.0/colors/selection-styling)
- [Columns](https://docs.automaticcss.com/3.0/columns/css-columns)

- [Dimension](https://docs.automaticcss.com/3.0/dimension/object-fit-classes)

- [Display & Visibility](https://docs.automaticcss.com/3.0/display-visibility/display-classes)

- [Elements](https://docs.automaticcss.com/3.0/elements/ribbons)

- [Flexbox](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids)

- [Forms](https://docs.automaticcss.com/3.0/forms/form-styling-basics)

- [Functions](https://docs.automaticcss.com/3.0/functions/calc)

- [Fundamentals](https://docs.automaticcss.com/3.0/fundamentals/how-to-use-a-utility-class)

- [Grids](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids)

- [Icons](https://docs.automaticcss.com/3.0/icons/icon-framework)

- [Layout](https://docs.automaticcss.com/3.0/layout/centering-classes)

- [Masks](https://docs.automaticcss.com/3.0/masks/gradient-fades)

- [Mixins](https://docs.automaticcss.com/3.0/mixins/clickable-parent)

- [Overlays](https://docs.automaticcss.com/3.0/overlays/overlay-classes)

- [Position & Z-index](https://docs.automaticcss.com/3.0/position-zindex/position-classes)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/setup/how-to-install-acss)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes)

- [Spacing](https://docs.automaticcss.com/3.0/spacing/padding-classes)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/typography/default-typography-styling)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem)


- [Home page](https://docs.automaticcss.com/)
- Colors
- Semantic Colors

Version: 3.x

On this page

# Semantic Colors

Aside from programmable brand colors, ACSS provides you with the following semantic colors:

- Warning (alert, caution)
- Info (general information)
- Success (safe, correct)
- Danger (error, wrong)

These follow the status color standard set by Bootstrap many years ago, providing colors that indicate a specific “notice” for the user and that \[typically\] have nothing to do with a website’s brand palette.

Note: Prior to v3.0, Semantic Colors were referred to as “contextual colors” This name was updated to “Semantic Colors” to eliminate confusion with the new Contextual Color System.

## Configuring Semantic Colors [​](https://docs.automaticcss.com/3.0/colors/semantic-colors\#configuring-semantic-colors "Direct link to Configuring Semantic Colors")

Semantic colors can easily be set in the Palette area of the dashboard.

![Semantic Color Dashboard](<Base64-Image-Removed>)

Semantic Color Dashboard

## Semantic Color Classes [​](https://docs.automaticcss.com/3.0/colors/semantic-colors\#semantic-color-classes "Direct link to Semantic Color Classes")

The following groups of classes have access to the semantic colors by default:

- `.text--`
- `.bg--`
- `.link--`

The class naming convention is the same as with all other colors in ACSS. Append `{color}` or `{color-shade}` to the above classes on the desired element (e.g. `.text--warning-light`)

## Status Color Variables [​](https://docs.automaticcss.com/3.0/colors/semantic-colors\#status-color-variables "Direct link to Status Color Variables")

You can access status color variables and color partials along with classes. These variables allow you to reference status colors or parts of status colors when creating custom classes or within custom CSS.

The naming conventions for status colors are the same as all the other colors in the ACSS system: `var(--{name})` and `var(--{name}-{shade}`.

The following partials are available for each status color:

- `{color}-hex`
- `{color}-hsl`
- `{color}-h`
- `{color}-s`
- `{color}-l`
- `{color}-rgb`
- `{color}-r`
- `{color}-g`
- `{color}-b`

These partials remove all limitations from the status color system, allowing you to make custom shades, transparencies, hovers, and more.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Card Framework](https://docs.automaticcss.com/3.0/cards/card-framework) [Next\\
\\
Palette Setup](https://docs.automaticcss.com/3.0/colors/palette-setup)

- [Configuring Semantic Colors](https://docs.automaticcss.com/3.0/colors/semantic-colors#configuring-semantic-colors)
- [Semantic Color Classes](https://docs.automaticcss.com/3.0/colors/semantic-colors#semantic-color-classes)
- [Status Color Variables](https://docs.automaticcss.com/3.0/colors/semantic-colors#status-color-variables)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.