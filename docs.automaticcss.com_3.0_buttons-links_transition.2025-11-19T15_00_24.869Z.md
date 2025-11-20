[Skip to main content](https://docs.automaticcss.com/3.0/buttons-links/transition#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/buttons-links/transition)

- [4.x](https://docs.automaticcss.com/buttons-links/transition)
- [3.x](https://docs.automaticcss.com/3.0/buttons-links/transition)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/buttons-links/transition#)

- [Backgrounds](https://docs.automaticcss.com/3.0/buttons-links/transition#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/buttons-links/transition#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/buttons-links/transition#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/buttons-links/transition#)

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
- [Cards](https://docs.automaticcss.com/3.0/buttons-links/transition#)

- [Colors](https://docs.automaticcss.com/3.0/buttons-links/transition#)

- [Columns](https://docs.automaticcss.com/3.0/buttons-links/transition#)

- [Dimension](https://docs.automaticcss.com/3.0/buttons-links/transition#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/buttons-links/transition#)

- [Elements](https://docs.automaticcss.com/3.0/buttons-links/transition#)

- [Flexbox](https://docs.automaticcss.com/3.0/buttons-links/transition#)

- [Forms](https://docs.automaticcss.com/3.0/buttons-links/transition#)

- [Functions](https://docs.automaticcss.com/3.0/buttons-links/transition#)

- [Fundamentals](https://docs.automaticcss.com/3.0/buttons-links/transition#)

- [Grids](https://docs.automaticcss.com/3.0/buttons-links/transition#)

- [Icons](https://docs.automaticcss.com/3.0/buttons-links/transition#)

- [Layout](https://docs.automaticcss.com/3.0/buttons-links/transition#)

- [Masks](https://docs.automaticcss.com/3.0/buttons-links/transition#)

- [Mixins](https://docs.automaticcss.com/3.0/buttons-links/transition#)

- [Overlays](https://docs.automaticcss.com/3.0/buttons-links/transition#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/buttons-links/transition#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/buttons-links/transition#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/buttons-links/transition#)

- [Spacing](https://docs.automaticcss.com/3.0/buttons-links/transition#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/buttons-links/transition#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/buttons-links/transition#)


- [Home page](https://docs.automaticcss.com/)
- Buttons & Links
- Transition

Version: 3.x

On this page

# Transition

It’s common for clickable and hoverable elements to have transition styling. It’s also common for clickable and hoverable elements to share transition styling for consistency purposes.

Given this fact, ACSS offers a global transition style which maps to two main utilities: `var(--transition)` and `.transition`.

For buttons and links, these utilities aren’t necessary because ACSS applies your global transition settings to by default (override available).

For other elements, though, you’ll need to apply the transition yourself. Here’s how you can use the transition variable for a hoverable/clickable card:

```css
.my-card {
    background-color: var(--bg-light);
    color: var(--text-dark);
    padding: var(--space-l);
    transition: var(--transition);
}
```

You could also just add `.transition` to the card, but that’s less efficient than using the variable on your custom class.

## How the Transition Utilities Work [​](https://docs.automaticcss.com/3.0/buttons-links/transition\#how-the-transition-utilities-work "Direct link to How the Transition Utilities Work")

The global transition style is set with multiple inputs in the dashboard. Three of the inputs are for your main transition properties:

![](https://docs.automaticcss.com/assets/images/global-transition-properties-4ca1184e3090c10f91611d2cff209876.webp)

- Duration
- Timing Function
- Delay

These three inputs map to corresponding variables:

- `var(--transition-duration)`
- `var(--transition-timing)`
- `var(--transition-delay)`

The fourth input is for assembling the actual transition. You do this by listing the properties you want to transition (e.g. `color`, `background`, `border`, etc.), followed by the references to each of the above properties. Each segment should be comma-separated.

Remember: The ACSS dashboard doesn’t require the use of `var()` and will strip all instances of `var()`. Therefore, just use the variable stems.

If you only want to transition the background property, it would look like this:

`background --transition-duration --transition-timing --transition-delay`

If you need to transition more than one property, use comma-separated values:

```html
background --transition-duration --transition-timing --transition-delay, color --transition-duration --transition-timing --transition-delay, border --transition-duration --transition-timing --transition-delay
```

Warning: The use of “all” is not recommended. While this is easier to write and manage, it can create performance issues.

## Custom Transitions That Leverage Global Transition Properties [​](https://docs.automaticcss.com/3.0/buttons-links/transition\#custom-transitions-that-leverage-global-transition-properties "Direct link to Custom Transitions That Leverage Global Transition Properties")

You’re not limited to using `.transition` and `var(--transition)`. If you want to set a custom transition style on an element, but reference specific global transition properties, you can easily do this.

```css
.my-card {
    background-color: var(--bg-light);
    color: var(--text-dark);
    padding: var(--space-l);
    transition: background .7s ease .2s, color var(--transition-duration) var(--transition-timing), border .1s ease-in .3s;
}
```

In the above example, we’re creating a custom transition with custom values, but referencing global transition values where desired.

You can also redefine the `var(--transition)` variable on any element. This allows you to override programmatic transition styling for a specific element.

Let’s say you have a loop of clickable cards that are all using `var(--transition)` and you want to set a completely different transition style on all even cards. Here’s how you can do this.

```css
.my-card:nth-child(2) {
    --transition: all .8s ease 0s;
}
```

And, don’t forget, you can calc stuff, too:

```css
.my-card:nth-child(2) {
    --transition: all calc(var(--transition-duration) * 2) ease calc(var(--transition-delay) * 2);
}
```

It’s pretty flexible!

## Removing Global Transition [​](https://docs.automaticcss.com/3.0/buttons-links/transition\#removing-global-transition "Direct link to Removing Global Transition")

If, for some reason, you don’t want any transition on elements, you can set the “Transition (Global)” input value to `none`.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Outline Buttons](https://docs.automaticcss.com/3.0/buttons-links/outline-buttons) [Next\\
\\
Link Styling](https://docs.automaticcss.com/3.0/buttons-links/links)

- [How the Transition Utilities Work](https://docs.automaticcss.com/3.0/buttons-links/transition#how-the-transition-utilities-work)
- [Custom Transitions That Leverage Global Transition Properties](https://docs.automaticcss.com/3.0/buttons-links/transition#custom-transitions-that-leverage-global-transition-properties)
- [Removing Global Transition](https://docs.automaticcss.com/3.0/buttons-links/transition#removing-global-transition)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.