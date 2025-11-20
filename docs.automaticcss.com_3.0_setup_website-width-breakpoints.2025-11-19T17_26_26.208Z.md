[Skip to main content](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints)

- [4.x](https://docs.automaticcss.com/setup/website-width-breakpoints)
- [3.x](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#)

- [Backgrounds](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#)

- [Cards](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#)

- [Colors](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#)

- [Columns](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#)

- [Dimension](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#)

- [Elements](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#)

- [Flexbox](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#)

- [Forms](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#)

- [Functions](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#)

- [Fundamentals](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#)

- [Grids](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#)

- [Icons](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#)

- [Layout](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#)

- [Masks](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#)

- [Mixins](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#)

- [Overlays](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#)

  - [How to Install ACSS](https://docs.automaticcss.com/3.0/setup/how-to-install-acss)
  - [Pro Mode & Classless Workflow](https://docs.automaticcss.com/3.0/setup/pro-mode)
  - [Website Width & Breakpoints](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints)
  - [Link Classes](https://docs.automaticcss.com/3.0/setup/link-classes)
- [Shadow & Filters](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#)

- [Spacing](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#)


- [Home page](https://docs.automaticcss.com/)
- Setup
- Website Width & Breakpoints

Version: 3.x

On this page

# Website Width & Breakpoints

Automatic.css conforms to your website’s actual dimensions (website width and viewport dimensions) for maximum accuracy in responsiveness. It also allows you to set custom breakpoints that match the specific WordPress page builder you’re using.

## Setting Website Width [​](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints\#setting-website-width "Direct link to Setting Website Width")

To set your website’s width, open the Viewport tab in the ACSS dashboard and change the Website Width input to your desired value:

![Website Dimensions Panel](<Base64-Image-Removed>)

Website Dimensions Panel

It’s essential that the website width in ACSS settings matches the website width or container width that you’ve set in your page builder. **The framework has to know your website’s dimensions in order for things like responsive typography, responsive spacing, and auto grids to function accurately.**

## Setting Basic Breakpoints [​](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints\#setting-basic-breakpoints "Direct link to Setting Basic Breakpoints")

ACSS has the following breakpoint options by default:

- XL (Laptop)
- L (Vertical Tablet)
- M (Horizontal Phone)
- S (Vertical Phone)

It’s best practice to make sure your largest breakpoint is equal to the website width you set in the Website Dimensions area (unless you’re using the extra breakpoints as detailed below).

Breakpoints are customizable via the Viewport tab:

![](<Base64-Image-Removed>)

Breakpoints Setup Panel

The most important thing to understand when setting up breakpoints is that they must align with the values you’ve set in your page builder. If the page builder and ACSS use two different sets of breakpoints, your responsiveness will be inconsistent.

Whatever changes you make to breakpoint values here must also be set in your page builder.

note

Because of the way some page builders show breakpoints in the builder (Oxygen Builder, for example), it may be necessary to set up your builder breakpoints at 1px less than your ACSS breakpoint values for maximum accuracy in the builder. Follow the latest setup documentation for your specific builder – **do not blindly follow old video tutorials**.

## Additional Breakpoints [​](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints\#additional-breakpoints "Direct link to Additional Breakpoints")

ACSS 2.4: Two New Customizable Breakpoints (XXL and XS) - YouTube

[Photo image of AutomaticCSS & Frames](https://www.youtube.com/channel/UCmdesvWCOO99obmX5nWK0QQ?embeds_referring_euri=https%3A%2F%2Fdocs.automaticcss.com%2F)

AutomaticCSS & Frames

5.61K subscribers

[ACSS 2.4: Two New Customizable Breakpoints (XXL and XS)](https://www.youtube.com/watch?v=39n6GEMdRtA)

AutomaticCSS & Frames

Search

Watch later

Share

Copy link

Info

Shopping

Tap to unmute

If playback doesn't begin shortly, try restarting your device.

Full screen is unavailable. [Learn More](https://support.google.com/youtube/answer/6276924)

More videos

## More videos

You're signed out

Videos you watch may be added to the TV's watch history and influence TV recommendations. To avoid this, cancel and sign in to YouTube on your computer.

CancelConfirm

Share

Include playlist

An error occurred while retrieving sharing information. Please try again later.

[Why am I seeing this?](https://support.google.com/youtube/answer/9004474?hl=en)

[Watch on](https://www.youtube.com/watch?v=39n6GEMdRtA&embeds_referring_euri=https%3A%2F%2Fdocs.automaticcss.com%2F)

0:00

0:00 / 8:24
•Live

•

Aside from the standard breakpoints, ACSS offers two additional breakpoints that are optional. These breakpoints are off by default, but can easily be turned on in the Viewport tab:

![](<Base64-Image-Removed>)

XXL and XS Breakpoint Activation

The XXL breakpoint is helpful if you design a site above the average width. Most websites are between 1140 and 1280px. If you design a site at 1366px, 1440px, or higher, you’ll likely find value in enabling the XXL breakpoint and shifting the other breakpoint values to minimize the gap between your largest breakpoint and the next breakpoint down.

If you find too much of a gap between one breakpoint and another, activating the XS breakpoint as an additional option can help.

## Mapping Breakpoints in Bricks Builder [​](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints\#mapping-breakpoints-in-bricks-builder "Direct link to Mapping Breakpoints in Bricks Builder")

Whether you’re sticking to the standard breakpoints or adding additional breakpoints, we recommend mapping all your ACSS breakpoints over to Bricks. This will keep the names and values consistent and ensure your site works fluidly.

First, ensure you’ve turned on Custom Breakpoints in Bricks’ settings:

![](https://docs.automaticcss.com/assets/images/bricks-custom-breakpoints-settings-scaled-1-ad5efcdcfa62e40f3d27295190e07cee.webp)

Bricks Custom Breakpoint Settings

Once that’s enabled, you can edit breakpoints in Bricks from any page as long as you have the builder open.

In the builder, click the three dots next to the breakpoints to open the editor panel.

![](<Base64-Image-Removed>)

Bricks Breakpoint Editor Panel

Bricks sets the top breakpoint as the “base” breakpoint by default. You can change the value of the base breakpoint, but you should never set any other breakpoint as the base breakpoint. This will break your site.

### If you’re using standard breakpoints: [​](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints\#if-youre-using-standard-breakpoints "Direct link to If you’re using standard breakpoints:")

1. Click the pencil next to the base breakpoint and change the name to “XL.” Make sure the value matches the XL breakpoint value set in ACSS.
2. Click the pencil next to the “tablet portrait” breakpoint and change the name to “L.” Make sure the value matches the L breakpoint value set in ACSS.
3. Click the pencil next to the “mobile landscape” breakpoint and change the name to “M.” Make sure the value matches the M breakpoint value set in ACSS.
4. Click the pencil next to the “mobile portrait” breakpoint and change the name to “S.” Make sure the value matches the S breakpoint value set in ACSS.

Now your breakpoint names in Bricks map perfectly to your breakpoint names in ACSS.

### If you’re using additional breakpoints: [​](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints\#if-youre-using-additional-breakpoints "Direct link to If you’re using additional breakpoints:")

1. Click the pencil next to the base breakpoint and change the value to your website width.
2. Click the pencil next to the “tablet portrait” breakpoint and change the name to “L.” Make sure the value matches the L breakpoint value set in ACSS.
3. Click the pencil next to the “mobile landscape” breakpoint and change the name to “M.” Make sure the value matches the M breakpoint value set in ACSS.
4. Click the pencil next to the “mobile portrait” breakpoint and change the name to “S.” Make sure the value matches the S breakpoint value set in ACSS.
5. Click the “+” sign to add a new breakpoint. Set the name to “XXL” and set the value to match the XXL breakpoint value you set in ACSS.
6. Click the “+” sign to add a new breakpoint. Set the name to “XL” and set the value to match the XL breakpoint value you set in ACSS.
7. If you added an XS breakpoint, click the “+” sign to add a new breakpoint. Set the name to “XS” and set the value to match the XS breakpoint value you set in ACSS.

Your custom/additional breakpoints now map perfectly to your breakpoint names and values in ACSS.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Pro Mode & Classless Workflow](https://docs.automaticcss.com/3.0/setup/pro-mode) [Next\\
\\
Link Classes](https://docs.automaticcss.com/3.0/setup/link-classes)

- [Setting Website Width](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#setting-website-width)
- [Setting Basic Breakpoints](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#setting-basic-breakpoints)
- [Additional Breakpoints](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#additional-breakpoints)
- [Mapping Breakpoints in Bricks Builder](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#mapping-breakpoints-in-bricks-builder)
  - [If you’re using standard breakpoints:](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#if-youre-using-standard-breakpoints)
  - [If you’re using additional breakpoints:](https://docs.automaticcss.com/3.0/setup/website-width-breakpoints#if-youre-using-additional-breakpoints)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.