[Skip to main content](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication)

- [4.x](https://docs.automaticcss.com/buttons-links/external-link-indication)
- [3.x](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#)

- [Backgrounds](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#)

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
- [Cards](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#)

- [Colors](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#)

- [Columns](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#)

- [Dimension](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#)

- [Elements](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#)

- [Flexbox](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#)

- [Forms](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#)

- [Functions](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#)

- [Fundamentals](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#)

- [Grids](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#)

- [Icons](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#)

- [Layout](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#)

- [Masks](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#)

- [Mixins](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#)

- [Overlays](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#)

- [Spacing](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#)


- [Home page](https://docs.automaticcss.com/)
- Buttons & Links
- External Link Indication

Version: 3.x

On this page

# External Link Indication

There’s a big debate on whether it’s acceptable to open external links in a new tab. Accessibility advocates tend to argue that they shouldn’t be used, while UX advocates and most users feel that opening external links in a new tab is preferred.

For the record, we side with UX advocates and users who prefer that external links open in a new tab as long as the process is executed properly.

How do you execute it properly?

- There should be a visual cue that the link will open in a new tab.
- There should be an auditory cue for screen readers that the link will open in a new tab.
- Only links to other domains should be opened in a new tab (never used for internal links).

ACSS lets you apply the visual and auditory cues automatically to any link that will open in a new tab or window with full control over each cue.

## Turning on External Link Indication [​](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication\#turning-on-external-link-indication "Direct link to Turning on External Link Indication")

![Indicate External Links Setting in ACSS](https://docs.automaticcss.com/assets/images/indicate-external-links-930x1024-ced74d4fa08fdc73dd84ff6c45e05a1c.webp)

Indicate External Links Setting in ACSS

To activate this feature, navigate to Buttons and Links and then click on the links tab. Find the “External Links” accordion and then enable “Indicate External Links.”

## Customizing the Indicators [​](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication\#customizing-the-indicators "Direct link to Customizing the Indicators")

Both the visual and auditory indicators are customizable via the following controls:

Panel for customizing external link indicators

- **External Link Indicator:** Accepts any [HTML entity code](https://www.toptal.com/designers/htmlarrows/).
- **Indicator Position:** Should the indicator come before or after the link?
- **Indicator Gap:** Space between the link and indicator text.
- **Indicator Size:** Size of the indicator.
- **Indicator Alignment:** Vertical alignment of the indicator.
- **Indicator Color/Hover:** Color of the indicator on non-hover and hover.
- **Indicator Weight:** Thickness of the indicator.
- **Indicator Offset:** Y/X translation values for the indicator.

### Indicator Exclusions (Removing Indication Programmatically) [​](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication\#indicator-exclusions-removing-indication-programmatically "Direct link to Indicator Exclusions (Removing Indication Programmatically)")

In some cases, you might want to exclude certain links, certain link contexts, links in certain areas, and so on. You can use the Indicator Exclusions feature for this.

By default, links that wrap images, figures, pictures, and SVGs are excluded via the :has() statement as long as those items are direct children of the link:

```css
:has(> img, > figure, > picture, > svg)
```

If there are other objects that you’re wrapping in a link where the indicator should not show up, you can simply add to the comma separated list within the `:has()` parenthesis.

If you want to exclude links by ID, Class, or some other selector context, you can add additional selectors after the has statement, as long as they’re comma separated:

```css
:has(> img, > figure, > picture, > svg), .exclude-this-link, #exclude-this-link
```

Any valid selector will work.

### Accessibility Text [​](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication\#accessibility-text "Direct link to Accessibility Text")

The last thing you can customize is the auditory cue. By default, ACSS uses “Link to external site.” When a screen reader reads your link text, it’ll read this auditory cue immediately after so the user knows the link will open a new tab.

For example, if your link text is , “this article about Hummingbirds,” a screen reader will announce, “this article about Hummingbirds, link to external site.”

You are free to customize this default announcement cue. Also, don’t forget that you’re in full control of the aria-label for any individual link should you need a more precise announcement. Just use HTML or the builder to add your own aria-label whenever you’re creating the link.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Button Recipes](https://docs.automaticcss.com/3.0/buttons-links/button-recipes) [Next\\
\\
Gradient Outline Buttons](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons)

- [Turning on External Link Indication](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#turning-on-external-link-indication)
- [Customizing the Indicators](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#customizing-the-indicators)
  - [Indicator Exclusions (Removing Indication Programmatically)](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#indicator-exclusions-removing-indication-programmatically)
  - [Accessibility Text](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication#accessibility-text)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.