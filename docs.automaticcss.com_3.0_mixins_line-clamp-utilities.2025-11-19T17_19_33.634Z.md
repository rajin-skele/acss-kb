[Skip to main content](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities)

- [4.x](https://docs.automaticcss.com/mixins/line-clamp-utilities)
- [3.x](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#)

- [Backgrounds](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#)

- [Cards](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#)

- [Colors](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#)

- [Columns](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#)

- [Dimension](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#)

- [Elements](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#)

- [Flexbox](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#)

- [Forms](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#)

- [Functions](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#)

- [Fundamentals](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#)

- [Grids](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#)

- [Icons](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#)

- [Layout](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#)

- [Masks](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#)

- [Mixins](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#)

  - [Clickable Parent](https://docs.automaticcss.com/3.0/mixins/clickable-parent)
  - [Focus Parent](https://docs.automaticcss.com/3.0/mixins/focus-parent)
  - [Card Container Mixin](https://docs.automaticcss.com/3.0/mixins/card-container-mixin)
  - [Button Mixins](https://docs.automaticcss.com/3.0/mixins/button-mixins)
  - [Auto Grid Mixin](https://docs.automaticcss.com/3.0/mixins/auto-grid-mixin)
  - [Border Mixin](https://docs.automaticcss.com/3.0/mixins/border-mixin)
  - [Breakpoint Mixins](https://docs.automaticcss.com/3.0/mixins/breakpoint-mixins)
  - [Centering Mixin](https://docs.automaticcss.com/3.0/mixins/centering-mixin)
  - [Content Grid Mixin](https://docs.automaticcss.com/3.0/mixins/content-grid-mixin)
  - [Gradient Fades](https://docs.automaticcss.com/3.0/mixins/gradient-fades)
  - [Heading & Text Style Mixins](https://docs.automaticcss.com/3.0/mixins/heading-text-style-mixins)
  - [Icon Mixin](https://docs.automaticcss.com/3.0/mixins/icon-mixin)
  - [Line Clamp Utilities](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities)
  - [Texture & Overlay Mixins](https://docs.automaticcss.com/3.0/mixins/texture-overlay-mixins)
  - [What are Mixins?](https://docs.automaticcss.com/3.0/mixins/what-are-mixins)
- [Overlays](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#)

- [Spacing](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#)


- [Home page](https://docs.automaticcss.com/)
- Mixins
- Line Clamp Utilities

Version: 3.x

On this page

# Line Clamp Utilities

**Note:** Functions and mixins are designed for use in the Custom SCSS area of the Automatic.css dashboard. They will not work in the builder inputs or builder CSS.

It’s often desirable to only show a few lines of text instead of a full paragraph. Sometimes this can be accomplished with a capable page builder via PHP, but sometimes it’s only possible with CSS (assuming you don’t want to introduce unnecessary JS).

In Automatic.css, clamping lines to a specific line count is as easy as adding the a `line-clamp--` utility class or calling a @line-clamp [recipe](https://docs.automaticcss.com/3.0/recipes).

## Line Clamp Classes [​](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities\#line-clamp-classes "Direct link to Line Clamp Classes")

The following classes are available:

- `line-clamp--1`
- `line-clamp--2`
- `line-clamp--3`
- `line-clamp--4`
- `line-clamp--5`
- `line-clamp--custom`

These are pretty self explanatory. They clamp the text to the desired number of lines.

If you need to clamp to more than five lines, you can use `.line-clamp--custom`. This needs to be paired with a locally scoped variable `var(--line-count)`. Set `var(--line-count)` to your desired number of lines.

Here’s what this looks like in Bricks:

![Custom Line Clamp in Bricks Builder](https://docs.automaticcss.com/assets/images/custom-line-clamp-bricks-fdce71cf09a7613dd163bd4df8633bc5.webp)

Custom Line Clamp in Bricks Builder

Note that the CSS for the line count is added at the ID level. You don’t want to add it to the class itself or the same count will apply every time you use the `.line-clamp--custom` class. Adding at the ID level makes the count unique to that instance of line clamp.

## Line Clamp Recipe [​](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities\#line-clamp-recipe "Direct link to Line Clamp Recipe")

If you’re working on a BEM class and want your line clamp to apply to a specific class, you can use an @recipe. Just write `@line-clamp;` in the element CSS box or ACSS’ custom CSS area and the code you need will auto-expand.

## Line Clamp Mixin [​](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities\#line-clamp-mixin "Direct link to Line Clamp Mixin")

If you’re working in SCSS, you can use the line clamp mixin like this:

```css
.my-clamped-text {
  @include line-clamp($line-count);
}
```

Replace `$line-count` with the desired number of lines.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Icon Mixin](https://docs.automaticcss.com/3.0/mixins/icon-mixin) [Next\\
\\
Texture & Overlay Mixins](https://docs.automaticcss.com/3.0/mixins/texture-overlay-mixins)

- [Line Clamp Classes](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#line-clamp-classes)
- [Line Clamp Recipe](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#line-clamp-recipe)
- [Line Clamp Mixin](https://docs.automaticcss.com/3.0/mixins/line-clamp-utilities#line-clamp-mixin)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.