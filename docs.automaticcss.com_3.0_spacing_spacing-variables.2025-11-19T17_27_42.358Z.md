[Skip to main content](https://docs.automaticcss.com/3.0/spacing/spacing-variables#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/spacing/spacing-variables)

- [4.x](https://docs.automaticcss.com/spacing/spacing-variables)
- [3.x](https://docs.automaticcss.com/3.0/spacing/spacing-variables)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/spacing/spacing-variables#)

- [Backgrounds](https://docs.automaticcss.com/3.0/spacing/spacing-variables#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/spacing/spacing-variables#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/spacing/spacing-variables#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/spacing/spacing-variables#)

- [Cards](https://docs.automaticcss.com/3.0/spacing/spacing-variables#)

- [Colors](https://docs.automaticcss.com/3.0/spacing/spacing-variables#)

- [Columns](https://docs.automaticcss.com/3.0/spacing/spacing-variables#)

- [Dimension](https://docs.automaticcss.com/3.0/spacing/spacing-variables#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/spacing/spacing-variables#)

- [Elements](https://docs.automaticcss.com/3.0/spacing/spacing-variables#)

- [Flexbox](https://docs.automaticcss.com/3.0/spacing/spacing-variables#)

- [Forms](https://docs.automaticcss.com/3.0/spacing/spacing-variables#)

- [Functions](https://docs.automaticcss.com/3.0/spacing/spacing-variables#)

- [Fundamentals](https://docs.automaticcss.com/3.0/spacing/spacing-variables#)

- [Grids](https://docs.automaticcss.com/3.0/spacing/spacing-variables#)

- [Icons](https://docs.automaticcss.com/3.0/spacing/spacing-variables#)

- [Layout](https://docs.automaticcss.com/3.0/spacing/spacing-variables#)

- [Masks](https://docs.automaticcss.com/3.0/spacing/spacing-variables#)

- [Mixins](https://docs.automaticcss.com/3.0/spacing/spacing-variables#)

- [Overlays](https://docs.automaticcss.com/3.0/spacing/spacing-variables#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/spacing/spacing-variables#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/spacing/spacing-variables#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/spacing/spacing-variables#)

- [Spacing](https://docs.automaticcss.com/3.0/spacing/spacing-variables#)

  - [Padding Classes](https://docs.automaticcss.com/3.0/spacing/padding-classes)
  - [Contextual Spacing](https://docs.automaticcss.com/3.0/spacing/contextual-spacing)
  - [Gap Utilities](https://docs.automaticcss.com/3.0/spacing/gap-utilities)
  - [Header Padding Classes](https://docs.automaticcss.com/3.0/spacing/header-padding-classes)
  - [Margin Classes](https://docs.automaticcss.com/3.0/spacing/margin-classes)
  - [Section Padding Classes](https://docs.automaticcss.com/3.0/spacing/section-padding-classes)
  - [Section Spacing Setup](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup)
  - [Section Spacing Variables](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables)
  - [Smart Spacing](https://docs.automaticcss.com/3.0/spacing/smart-spacing)
  - [Spacing Variables](https://docs.automaticcss.com/3.0/spacing/spacing-variables)
  - [Standard Spacing Setup](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup)
- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/spacing/spacing-variables#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/spacing/spacing-variables#)


- [Home page](https://docs.automaticcss.com/)
- Spacing
- Spacing Variables

Version: 3.x

On this page

# Spacing Variables

Spacing variables allow you to hook into the ACSS spacing system for establishing consistent, responsive spacing for things like margins, padding, and gaps.

The most important thing to wrap your head around is that **spacing is spacing**. Unlike with classes, which have to declare what they’re applying spacing to (e.g. margin-top), spacing variables are just pure spacing values. They can be used anywhere, so they don’t require specific names.

For example, let’s say you want to apply padding to a testimonial card you’re creating. Since this is a re-usable element, you’re creating a BEM class for it called `.testimonial-card` and assigning all styles to the custom class instead of using utility classes.

Here’s what that would look like:

```css
.testimonial-card {
    padding: var(--space-m);
}
```

Notice there is no `var(--pad-m)` variable. Once again, **spacing is just spacing** and variables are just values. You could use the same value to gap the card’s content out:

```css
.testimonial-card {
    display: flex;
    flex-direction: column;
    padding: var(--space-m);
    gap: var(--space-m);
}
```

The only exception here would be [contextual variables](https://docs.automaticcss.com/3.0/spacing/contextual-spacing).

This makes life super easy when styling custom classes. There are very few variables to know and they’re super easy to use without a lot of decision-making.

## Section Spacing & Footer Spacing [​](https://docs.automaticcss.com/3.0/spacing/spacing-variables\#section-spacing--footer-spacing "Direct link to Section Spacing & Footer Spacing")

Sections and footers typically demand much more spacing than other boxes. If you’re creating a custom class for section padding or using a variable at the ID level on a particular section or within your footer, we recommend using ACSS’s [section spacing variables](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables) instead of regular spacing variables. This also keeps things contextually accurate.

## Fine Tuning Spacing with `Calc()` [​](https://docs.automaticcss.com/3.0/spacing/spacing-variables\#fine-tuning-spacing-with-calc "Direct link to fine-tuning-spacing-with-calc")

When using variables, you’re not limited to the available t-shirt sizes by default. You can achieve any value in between each size by using a spacing variable within a `calc()` function.

Let’s say that `--space-l` was \*almost\* perfect, but you want just a little less spacing. It’s easy!

```css
.testimonial-card {
    padding: calc(var(--space-l) / 1.1);
}
```

This calculation reduces the padding value by 10%.

Dividing will reduce the value and multiplying will amplify it. Using decimals will give you fine-tuning control.

The only thing to potentially keep in mind here is your website’s spacing scale:

![ACSS Spacing Scale](https://docs.automaticcss.com/assets/images/spacing-scale-9270f661c5efd32e7ebda73f7daec45b.webp)

ACSS Spacing Scale

The value for your scale will help you decide whether you should multiply or divide.

If my scale is 1.5, then the halfway point between sizes is 1.25. This means that my logical adjustment range for each size is up to 1.25 down or up from the size I chose. Anything adjustment beyond that means I should probably base my sizing off the next size up or down (from “m,” that would mean switching to “s” or “l.”).

While this isn’t a requirement (nothing will break if you ignore this suggestion), it keeps things logically consistent. The below styling makes objectively zero sense:

```css
.testimonial-card {
    padding: calc(var(--space-m) * 1.5);
}
```

The value of this calc exactly matches the value of `var(--space-l)`, so `var(--space-l)` should be used instead. Even 1.4 wouldn’t make much sense because you’re getting too far away from the initial value. It would be more logical to do `calc(var(--space-l) / 1.1)` than to do `calc(var(--space-m) * 1.4)`.

The principle is to keep the adjustments as small as possible.

## Using spacing variables to move elements a known amount [​](https://docs.automaticcss.com/3.0/spacing/spacing-variables\#using-spacing-variables-to-move-elements-a-known-amount "Direct link to Using spacing variables to move elements a known amount")

Spacing variables also come in handy when you need to shift an elements position, either with absolute positioning, relative positioning, fixed positioning, or negative margin.

Let’s say I want to make an image overlap with the section above it. For that to happen, it needs to travel a distance equal to the top padding of the section it’s in, plus the amount of whatever overlap you want. Not only that, but we probably want to add some bottom padding to the section being overlapped to ensure the white space stays consistent.

Using variables for all of this makes this super easy, consistent, and maintainable.

### Creating the overlap [​](https://docs.automaticcss.com/3.0/spacing/spacing-variables\#creating-the-overlap "Direct link to Creating the overlap")

To make the image overlap the section above it, we need to use negative margin. The value is the sum of the section padding plus overlap:

```css
.overlapping-image {
    margin-block-start: calc((var(--section-space-m) + var(--space-l)) * -1);
}
```

`--section-space-m` is the known value for the section’s block padding, so we take that and then add `--space-l` to it (that’s the amount of overlap we want). Lastly, we multiply that by “-1” to make these values negative.

With the overlap achieved, we then want to adjust the bottom padding of the section being overlapped. How much do we adjust it by? The exact opposite of the overlap we just created:

```css
.overlapped-section {
    padding-block-end: calc(var(--section-space-m) + var(--space-l));
}
```

See, there are no random “magic numbers” to manage. It’s all done with variables, removing a lot of thinking and keeping things super clean.

## Variables Are King [​](https://docs.automaticcss.com/3.0/spacing/spacing-variables\#variables-are-king "Direct link to Variables Are King")

Variables are much more powerful than utility classes because they can be fine-tuned and they can be attached to custom classes for maximum scalability and maintainability. This is why we advocate for a [Pro Mode](https://docs.automaticcss.com/3.0/setup/pro-mode) approach to development where utility classes are used sparingly and most of the work is done with custom classes and variables.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Smart Spacing](https://docs.automaticcss.com/3.0/spacing/smart-spacing) [Next\\
\\
Standard Spacing Setup](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup)

- [Section Spacing & Footer Spacing](https://docs.automaticcss.com/3.0/spacing/spacing-variables#section-spacing--footer-spacing)
- [Fine Tuning Spacing with `Calc()`](https://docs.automaticcss.com/3.0/spacing/spacing-variables#fine-tuning-spacing-with-calc)
- [Using spacing variables to move elements a known amount](https://docs.automaticcss.com/3.0/spacing/spacing-variables#using-spacing-variables-to-move-elements-a-known-amount)
  - [Creating the overlap](https://docs.automaticcss.com/3.0/spacing/spacing-variables#creating-the-overlap)
- [Variables Are King](https://docs.automaticcss.com/3.0/spacing/spacing-variables#variables-are-king)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.