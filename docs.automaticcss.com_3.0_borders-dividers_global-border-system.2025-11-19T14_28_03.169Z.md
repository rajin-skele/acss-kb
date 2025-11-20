[Skip to main content](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system)

- [4.x](https://docs.automaticcss.com/borders-dividers/global-border-system)
- [3.x](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#)

- [Backgrounds](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#)

  - [Global Border System](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system)
  - [Global Divider System](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system)
  - [Inverted Radius Framework](https://docs.automaticcss.com/3.0/borders-dividers/inverted-radius-framework)
- [Builder Configuration](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#)

- [Cards](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#)

- [Colors](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#)

- [Columns](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#)

- [Dimension](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#)

- [Elements](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#)

- [Flexbox](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#)

- [Forms](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#)

- [Functions](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#)

- [Fundamentals](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#)

- [Grids](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#)

- [Icons](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#)

- [Layout](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#)

- [Masks](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#)

- [Mixins](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#)

- [Overlays](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#)

- [Spacing](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#)


- [Home page](https://docs.automaticcss.com/)
- Borders & Dividers
- Global Border System

Version: 3.x

On this page

# Global Border System

Borders in web design are elements of design that tend to be consistent throughout an entire website. For this reason, ACSS features a global border system to establish:

- Global Border Radius
- Global Border Width
- Global Border Style
- Global Border Color (Light Version)
- Global Border Color (Dark Version)
- Global Border Styling

Let’s take a look at how all this comes together and gets used throughout your website.

## Global Border Radius [​](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system\#global-border-radius "Direct link to Global Border Radius")

**What you need to know:** Use `var(--radius)` whenever you need to create border radius.

It’s uncommon to use different radius values throughout a website (with one exception). Therefore, we should have a single radius token that stores our primary radius value.

ACSS uses `var(--radius)` for this.

The exception is with a concept called [concentric radius](https://www.30secondsofcode.org/css/s/nested-border-radius/). Unfortunately, concentric radius values can’t be mapped to a single variable since they’re heavily dependent on context and knowing the values of local elements.

For this reason, we’ve introduced [@recipes](https://docs.automaticcss.com/3.0/recipes) for creating concentric radii.

**Note:** If your website’s design does not use border radius anywhere, set this global value to “0.”

## Auto Radius [​](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system\#auto-radius "Direct link to Auto Radius")

You can automatically add your site’s default radius to elements programmatically by turning on the “Add Radius Automatically” switch and targeting specific CSS selectors.

![ACSS Auto Radius Option](https://docs.automaticcss.com/assets/images/auto-radius-option-78ff18731b483b6cb12dc60e39a6361d.webp)

ACSS Auto Radius Option

By default, we add radius to `img` (image) and `figure` elements that don’t contain images. You can add any other selectors here that you’d like. Just make sure to wrap each selector in quotes and comma-separate them.

## Global Border Styling [​](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system\#global-border-styling "Direct link to Global Border Styling")

**What you need to know:** Use `var(--border)`, `var(--border-light)`, or `var(--border-dark)` whenever you need to add border.

Aside from border radius, creating a global border style involves three properties:

- **Border Width** via `var(--border-size)`
- **Border Style** via `var(--border-style)`
- **Border Color** via `var(--border-color-light)` or `var(--border-color-dark)`

ACSS allows you to set all three of these from the dashboard with color having both light and dark variations.

These properties combine together in a global variable called var(–border). This allows you to add your global border style to any element like this:

```css
.card {
    border: var(--border);
}
```

The global border style is either light by default or dark by default, depending on what you choose in the dashboard. If you need the alternate version, you can simply call it with its own variable, like this:

```css
.card {
    border: var(--border-light);
}
```

You can also modify the border style per instance by modifying the tokens locally (should only be needed in rare cases):

```css
.card {
    --border-width: 5px;
    --border-style: dashed;
    border: var(--border);
}
```

## Global Border Style + Global Radius [​](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system\#global-border-style--global-radius "Direct link to Global Border Style + Global Radius")

Keep in mind that border-radius is not part of the shorthand border property, so it’s not included in `var(--border)`. In order to get an element to have both the global radius and your global border style, you need to declare both, like this:

```css
.card {
    border: var(--border);
    border-radius: var(--radius);
}
```

## Border Classes [​](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system\#border-classes "Direct link to Border Classes")

ACSS 3.0 introduces three classes for applying border styles:

- `.border`
- `.border--dark`
- `.border--light`

Unlike `var(--border)`, the border classes do apply both the global border style and global border radius at the same time. There’s also a standalone `.radius` class for applying your global border radius.

Last updated on **Nov 17, 2025**

[Previous\\
\\
“Is Background” (.is-bg)](https://docs.automaticcss.com/3.0/backgrounds/is-background-is-bg) [Next\\
\\
Global Divider System](https://docs.automaticcss.com/3.0/borders-dividers/global-divider-system)

- [Global Border Radius](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#global-border-radius)
- [Auto Radius](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#auto-radius)
- [Global Border Styling](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#global-border-styling)
- [Global Border Style + Global Radius](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#global-border-style--global-radius)
- [Border Classes](https://docs.automaticcss.com/3.0/borders-dividers/global-border-system#border-classes)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.