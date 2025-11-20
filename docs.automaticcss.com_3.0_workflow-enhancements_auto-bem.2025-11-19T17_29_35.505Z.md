[Skip to main content](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem)

- [4.x](https://docs.automaticcss.com/workflow-enhancements/auto-bem)
- [3.x](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#)

- [Backgrounds](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#)

- [Cards](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#)

- [Colors](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#)

- [Columns](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#)

- [Dimension](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#)

- [Elements](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#)

- [Flexbox](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#)

- [Forms](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#)

- [Functions](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#)

- [Fundamentals](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#)

- [Grids](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#)

- [Icons](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#)

- [Layout](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#)

- [Masks](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#)

- [Mixins](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#)

- [Overlays](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#)

- [Spacing](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#)

  - [Auto-BEM Builder Enhancement Feature](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem)
  - [Real-Time Dashboard](https://docs.automaticcss.com/3.0/workflow-enhancements/real-time-dashboard)
  - [Bricks Button UI Compatibility](https://docs.automaticcss.com/3.0/workflow-enhancements/bricks-button-ui-compatibility)
  - [Pixel to Rem Auto-Conversion](https://docs.automaticcss.com/3.0/workflow-enhancements/prem)
  - [Right Click Context Menu](https://docs.automaticcss.com/3.0/workflow-enhancements/right-click-context-menu)
  - [Variable Expansion & Validation](https://docs.automaticcss.com/3.0/workflow-enhancements/variable-expansion-validation)

- [Home page](https://docs.automaticcss.com/)
- Workflow enhancements
- Auto-BEM Builder Enhancement Feature

Version: 3.x

On this page

# Auto-BEM Builder Enhancement Feature

Auto-BEM revolutionizes the way users add custom classes in page builders. This feature automatically adds a custom class to a parent and all its children in two clicks using [BEM methodology](https://youtu.be/tha_ynmZRaA?si=IsUrXBGC3EB-r5T4) for proper organization and maintainability.

The class names are derived from the element name in the structure panel but can quickly and easily be overridden during the class creation process.

That’s not all, though! Keep reading for a full breakdown of all features.

## Activating Auto-BEM Functionality [​](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem\#activating-auto-bem-functionality "Direct link to Activating Auto-BEM Functionality")

To use Auto-BEM in a supported page builder, first activate it from the ACSS dashboard:

![ACSS Auto-BEM Settings in Dashboard](https://docs.automaticcss.com/assets/images/auto-bem-settings-77bb2dfac7072f6a983b32aba14d461b.webp)

Once it’s activated and you save changes, you can open the builder.

The Auto-BEM feature will show up in the structure panel. The “BEM” indicator may be slightly different depending on the builder you’re using, but look for a “BEM” label on any parent element.

## Creating BEM Classes [​](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem\#creating-bem-classes "Direct link to Creating BEM Classes")

The primary use of this feature is to create BEM classes for the parent element and all its children.

As an example, let’s say we have a “service card” with two internal wrappers and elements within those. Without Auto-BEM, you have to manually select every element one by one and type the class name with the BEM extensions. With Auto-BEM enabled, you have two options:

1. Double-click the “BEM” badge to apply BEM classes to all elements instantly.
2. Single-click the “BEM” badge to open the Auto-BEM panel.

If you single-click the BEM badge, here’s what you’ll see:

A positionable panel appears, showing you the parent element and all of its children with proper nesting structure. By default, the class names are mapped to the names of the elements in the structure panel.

If you need to make changes to the class names, you can click any class name directly in the Auto-BEM panel and edit it. If you want to sync this edit back to the structure panel, enable the “Sync Labels” toggle.

When you’re ready to apply the classes to the elements, click “Apply Classes.” Now you’re all set to begin styling!

## Excluding Elements From Auto-BEM [​](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem\#excluding-elements-from-auto-bem "Direct link to Excluding Elements From Auto-BEM")

There might be cases where you want to exclude an element or group of elements from getting Auto-BEM classes. This is easy to do by hovering over the element in the Auto-BEM panel and clicking the “X” icon.

Now, all elements will receive classes except the excluded elements.

## Excluding Words From Auto-BEM [​](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem\#excluding-words-from-auto-bem "Direct link to Excluding Words From Auto-BEM")

There could be times when you want a small note in the structure panel, but you don’t want this text applied to classes when using Auto-BEM. For example, some users write “(CSS)” to denote that an element has custom CSS.

For this reason, any text wrapped in “()” or “\[\]” will be ignored by Auto-BEM.

## Existing Class Handling [​](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem\#existing-class-handling "Direct link to Existing Class Handling")

If a parent and its children already have BEM classes when you click the BEM badge, a common case for [Frames](https://getframes.io/) users or users of other layout and block packs, Auto-BEM will automatically detect this and present you with options for handling the existing classes.

Options include:

- **“Rename”** — Will simply rename the classes in the database while retaining all existing styles (Note: Renaming classes is not possible in Oxygen).
- **“Create New & Remove Old”** – Creates new BEM classes and removes the old ones from elements (includes the option to copy styles to the new classes)
- **“Create New & Delete Old”** – Creates new BEM classes and deletes the old ones from the database (includes the option to copy styles to the new classes)
- **“Create New & Keep Old”** – Creates new BEM classes and leaves the old ones in place (includes the option to copy styles to the new classes)

Frames users can now preserve all frames in their default state without losing BEM functionality and without having to create and delete classes manually.

**Important Note:** You will only see the above handling options when clicking the BEM button on “blocks” that have “element” children. If the only direct child of a block is another block, you won’t see these handling options. We can’t auto-BEM elements that don’t exist, so it’s important to make sure you’re selecting a block that actually has element children.

We hope you love this new feature as much as we do, and we’re excited to bring even more functionality and efficiency to this process.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Typography Variables](https://docs.automaticcss.com/3.0/typography/typography-variables) [Next\\
\\
Real-Time Dashboard](https://docs.automaticcss.com/3.0/workflow-enhancements/real-time-dashboard)

- [Activating Auto-BEM Functionality](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#activating-auto-bem-functionality)
- [Creating BEM Classes](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#creating-bem-classes)
- [Excluding Elements From Auto-BEM](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#excluding-elements-from-auto-bem)
- [Excluding Words From Auto-BEM](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#excluding-words-from-auto-bem)
- [Existing Class Handling](https://docs.automaticcss.com/3.0/workflow-enhancements/auto-bem#existing-class-handling)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.