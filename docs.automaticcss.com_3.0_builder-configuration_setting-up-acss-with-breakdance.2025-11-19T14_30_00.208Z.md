[Skip to main content](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance)

- [4.x](https://docs.automaticcss.com/)
- [3.x](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance#)

- [Backgrounds](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance#)

  - [ACSS & Bricks Builder Setup](https://docs.automaticcss.com/3.0/builder-configuration/how-to-setup-acss-with-bricks-builder)
  - [ACSS & Cwicly Setup](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-cwicly)
  - [ACSS & Breakdance Setup](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance)
  - [ACSS & Oxygen Builder Setup](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-oxygen)
  - [ACSS & GeneratePress & GenerateBlocks Setup](https://docs.automaticcss.com/3.0/builder-configuration/acss-generatepress-generateblocks-setup)
  - [ACSS & Gutenberg Setup](https://docs.automaticcss.com/3.0/builder-configuration/acss-gutenberg-setup)
- [Buttons & Links](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance#)

- [Cards](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance#)

- [Colors](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance#)

- [Columns](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance#)

- [Dimension](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance#)

- [Elements](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance#)

- [Flexbox](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance#)

- [Forms](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance#)

- [Functions](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance#)

- [Fundamentals](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance#)

- [Grids](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance#)

- [Icons](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance#)

- [Layout](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance#)

- [Masks](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance#)

- [Mixins](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance#)

- [Overlays](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance#)

- [Spacing](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance#)


- [Home page](https://docs.automaticcss.com/)
- Builder Configuration
- ACSS & Breakdance Setup

Version: 3.x

On this page

# ACSS & Breakdance Setup

Using Automatic.css with [Breakdance](https://geni.us/zbsUtcp) is easy.

1. Install Breakdance. It’s important that Breakdance is installed prior to installing Automatic.css.
2. Install the Automatic.css.
3. Configure your desired settings in Automatic.css.

Breakdance doesn’t load any intrusive global styles by default, so there’s nothing else to do. You are free to start using ACSS features inside of Breakdance. In fact, we recommend not setting any global styles in the global settings area in Breakdance — Automatic.css already sets all of the global styles you need.

## Builder Notes [​](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance\#builder-notes "Direct link to Builder Notes")

Please be aware of the following idiosyncracies related to Breakdance:

### Sections & Section Padding [​](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance\#sections--section-padding "Direct link to Sections & Section Padding")

Breakdance uses a different [section structure than recommended](https://geary.co/section-structure/) and doesn’t provide users access to the inner wrapper. For this reason, you’ll need a slight shift in how you manage section padding.

The normal padding input fields won’t work for changing section padding because these inputs are linked to the inaccessible inner wrapper. ACSS puts padding in the actual section element where it’s supposed to be, so to change section padding in Breakdance you’ll need to use one of two methods:

1. Use `.pad-section--` [utility classes](https://docs.automaticcss.com/3.0/spacing/section-padding-classes).
2. Use the padding inputs attached to the section wrapper element in Breakdance.

Here’s a look at the wrapper inputs you’ll want to use:

![Editing section padding in Breakdance](https://docs.automaticcss.com/assets/images/breakdance-section-padding-1024x698-5dac28a2d1ef6a240851a63f52093cfa.webp)

Last updated on **Nov 17, 2025**

[Previous\\
\\
ACSS & Cwicly Setup](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-cwicly) [Next\\
\\
ACSS & Oxygen Builder Setup](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-oxygen)

- [Builder Notes](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance#builder-notes)
  - [Sections & Section Padding](https://docs.automaticcss.com/3.0/builder-configuration/setting-up-acss-with-breakdance#sections--section-padding)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.