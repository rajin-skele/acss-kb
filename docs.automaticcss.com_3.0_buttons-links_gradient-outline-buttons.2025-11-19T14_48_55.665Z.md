[Skip to main content](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons)

- [4.x](https://docs.automaticcss.com/buttons-links/gradient-outline-buttons)
- [3.x](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#)

- [Backgrounds](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#)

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
- [Cards](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#)

- [Colors](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#)

- [Columns](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#)

- [Dimension](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#)

- [Elements](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#)

- [Flexbox](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#)

- [Forms](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#)

- [Functions](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#)

- [Fundamentals](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#)

- [Grids](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#)

- [Icons](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#)

- [Layout](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#)

- [Masks](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#)

- [Mixins](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#)

- [Overlays](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#)

- [Spacing](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#)


- [Home page](https://docs.automaticcss.com/)
- Buttons & Links
- Gradient Outline Buttons

Version: 3.x

On this page

# Gradient Outline Buttons

Many users have asked how to approach gradient outline buttons using ACSS. While the ACSS button framework gets you 80% of the way there, we need to add some custom CSS to get the final effect. Here’s how it’s done:

## Pre-requisite [​](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons\#pre-requisite "Direct link to Pre-requisite")

Get all your [global button defaults](https://docs.automaticcss.com/3.0/buttons-links/buttons) setup in the ACSS dashboard. We’ll be setting this custom gradient outline style as the “primary” button style, so make sure “Primary” color is active and the “Primary” button style is activated. These are both active by default in ACSS, so you should be good to go out of the box.

## Step \#1: Custom Background [​](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons\#step-1-custom-background "Direct link to Step \#1: Custom Background")

![primary button style panel](https://docs.automaticcss.com/assets/images/CleanShot-2024-12-02-at-17.45.35-42cc1249e036f3058a56d748e6db53cd.webp)

Navigate to the Primary button styles panel in the ACSS dashboard. Set the background and background-hover fields to:

```css
linear-gradient(var(--gradient-angle), var(--gradient-color-1), var(--gradient-color-2));
```

We’re going to use custom tokens here because we need to declare them as transitionable properties, assuming you want them to transition on hover.

## Step \#2: Declare the Properties for Transition [​](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons\#step-2-declare-the-properties-for-transition "Direct link to Step \#2: Declare the Properties for Transition")

If you want to transition colors in CSS, you need to declare them using the new `@property` syntax. In the Custom SCSS dashboard in ACSS, define them like this:

```css
@property --gradient-color-1 {
    initial-value: transparent;
}

@property --gradient-color-2 {
    initial-value: transparent;
}
```

We’re going to set the `initial-value` to transparent since we need the button to be transparent by default.

## Step \#3: Primary Button Styles [​](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons\#step-3-primary-button-styles "Direct link to Step \#3: Primary Button Styles")

To make this effect work, we need to:

1. Get rid of the border that’s normally on our buttons
2. Position the buttons relative so they can support a pseudo element
3. Adjust the padding to account for the now-removed border
4. Set the transition for our gradient colors

Here’s what the CSS looks like for this step:

```css
.btn--primary.btn--primary {
    --gradient-angle: 45deg;
    --gradient-transition: --gradient-color-1 var(--transition-duration) var(--transition-timing), --gradient-color-2 var(--transition-duration) var(--transition-timing);
    position: relative;
    border: none !important;
    padding-block: calc(var(--btn-padding-block) + var(--btn-outline-border-width));
    padding-inline: calc(var(--btn-padding-inline) + var(--btn-outline-border-width));
    transition: var(--gradient-transition); }
```

Here are some notes:

- We’re declaring the class twice to make sure we don’t encounter any specificity issues.
- We’re declaring the `--gradient-angle` here.
- We’re declaring the `--gradient-transition` here, as a new locally scoped variable, since we’ll need to use it in two different places.
- We’re using ACSS’ `transition-duration` and `transition-timing` to maintain sync between your custom code and ACSS for transitions. You can always redefine these for your buttons if you’d like.
- We’re using ACSS’ `btn-outline-border-width`, `btn-padding-block`, and `btn-padding-inline` to maintain perfect sync between your custom code and ACSS for button padding and border width.

## Step \#4: Pseudo Element [​](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons\#step-4-pseudo-element "Direct link to Step \#4: Pseudo Element")

The effect we’re using works by creating a gradient pseudo element and then using a mask to cut a rectangle out of it, giving the appearance of a gradient outline. There are other approaches you can take, but this one creates smoother gradients, maintains proper radius, and makes transitions easier.

Here’s the code, which you can nest inside of the previous code block when you’re using the SCSS dashboard in ACSS:

```css
&::before {
    --gradient-color-1: var(--secondary);
    --gradient-color-2: var(--primary);
    content: '';
    position: absolute;
    inset: 0;
    border-radius: inherit;
    padding: var(--btn-outline-border-width);
    background: linear-gradient(var(--gradient-angle), var(--gradient-color-1), var(--gradient-color-2));
    -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
    mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
    -webkit-mask-composite: xor;
    mask-composite: exclude;
    transition: var(--gradient-transition); }
```

Notes:

- Since `gradient-color-1` and `gradient-color-2` have their initial value set to transparent, we need to define actual color values here on the pseudo element.
- `position: absolute;` and `inset: 0;` work together to make the pseudo element the exact size of your button.
- `padding: var(--btn-outline-border-width);` creates an offset away from the mask, equal to your outline button border width, giving the proper appearance of a border.
- The mask is just a white rectangle set to exclude or “mask” the white area.
- We re-declare the transition here so the gradient “border” can be transitioned along with the background.

## Step \#5: Hover Styles [​](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons\#step-5-hover-styles "Direct link to Step \#5: Hover Styles")

Setting up the button styles the way we have makes adjusting hover styles super easy. You can nest this code in your original code block:

```css
&:hover {
	--gradient-color-1: var(--primary);
	--gradient-color-2: var(--secondary);

	&::before {
		--gradient-color-1: var(--primary);
		--gradient-color-2: var(--secondary);
	}
}
```

Notes:

- Remember, the gradient colors are transparent by default, so just give them values for the hover state.
- The `&::before` attaches itself to `&:hover` so you can also give the gradient border new values on hover. These are ideally opposite of the initial values you declared for the border (else nothing will change) and should match the hover color values for the button (so the button background and border seamlessly merge).

## Full Code [​](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons\#full-code "Direct link to Full Code")

For SCSS:

```css
@property --gradient-color-1 {
	initial-value: transparent;
}

@property --gradient-color-2 {
	initial-value: transparent;
}

.btn--primary.btn--primary {
	--gradient-angle: 45deg;
	--gradient-transition: --gradient-color-1 .6s ease, --gradient-color-2 var(--transition-duration) var(--transition-timing);
	position: relative;
	border: none !important;
	padding-block: calc(var(--btn-padding-block) + var(--btn-outline-border-width));
	padding-inline: calc(var(--btn-padding-inline) + var(--btn-outline-border-width));
	transition: var(--gradient-transition);

	&::before {
		--gradient-color-1: var(--secondary);
		--gradient-color-2: var(--primary);
		content: '';
		position: absolute;
		inset: 0;
		border-radius: inherit;
		padding: var(--btn-outline-border-width);
		background: linear-gradient(var(--gradient-angle), var(--gradient-color-1), var(--gradient-color-2));
		-webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
		mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
		-webkit-mask-composite: xor;
		mask-composite: exclude;
		transition: var(--gradient-transition);
	}

	&:hover {
		--gradient-color-1: var(--primary);
		--gradient-color-2: var(--secondary);

		&::before {
			--gradient-color-1: var(--primary);
			--gradient-color-2: var(--secondary);
		}
	}
}
```

Vanilla CSS:

```css
@property --gradient-color-1 {
	syntax: " <color>";
	inherits: false;
	initial-value: transparent;
}

@property --gradient-color-2 {
	syntax: " <color>";
	inherits: false;
	initial-value: transparent;
}

.btn--primary.btn--primary {
	--gradient-angle: 45deg;
	--gradient-transition: --gradient-color-1 .6s ease, --gradient-color-2 var(--transition-duration) var(--transition-timing);
	position: relative;
	border: none !important;
	padding-block: calc(var(--btn-padding-block) + var(--btn-outline-border-width));
	padding-inline: calc(var(--btn-padding-inline) + var(--btn-outline-border-width));
	transition: var(--gradient-transition);
}

.btn--primary.btn--primary::before {
	--gradient-color-1: var(--secondary);
	--gradient-color-2: var(--primary);
	content: '';
	position: absolute;
	inset: 0;
	border-radius: inherit;
	padding: var(--btn-outline-border-width);
	background: linear-gradient(var(--gradient-angle), var(--gradient-color-1), var(--gradient-color-2));
	-webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
	mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
	-webkit-mask-composite: xor;
	mask-composite: exclude;
	transition: var(--gradient-transition);
}

.btn--primary.btn--primary:hover {
	--gradient-color-1: var(--primary);
	--gradient-color-2: var(--secondary);
}

.btn--primary.btn--primary:hover::before {
	--gradient-color-1: var(--primary);
	--gradient-color-2: var(--secondary);
}
```

Last updated on **Nov 17, 2025**

[Previous\\
\\
External Link Indication](https://docs.automaticcss.com/3.0/buttons-links/external-link-indication) [Next\\
\\
Auto Button Styling & Exclusions](https://docs.automaticcss.com/3.0/buttons-links/auto-button-styling-exclusions)

- [Pre-requisite](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#pre-requisite)
- [Step #1: Custom Background](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#step-1-custom-background)
- [Step #2: Declare the Properties for Transition](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#step-2-declare-the-properties-for-transition)
- [Step #3: Primary Button Styles](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#step-3-primary-button-styles)
- [Step #4: Pseudo Element](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#step-4-pseudo-element)
- [Step #5: Hover Styles](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#step-5-hover-styles)
- [Full Code](https://docs.automaticcss.com/3.0/buttons-links/gradient-outline-buttons#full-code)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.