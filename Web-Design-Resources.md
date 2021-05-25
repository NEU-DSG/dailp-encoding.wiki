## Resources
- [Web Accessibility Checklist](https://webaim.org/standards/wcag/checklist): This one is a bit long and it covers standard accessibility requirements well. Colors and labels are important, but it is way more than that. Answers the questions:
  - "What makes a web page 'accessible'?"
  - "What guidelines should I follow to meet foundational web accessibility standards?"
- [This blog post about accessible color schemes](https://stephaniewalter.design/blog/color-accessibility-tools-resources-to-design-inclusive-products/) has links to a bunch of tools and mentions a few of the basic guidelines, like "Don’t use color as the only visual means of conveying information"
- [Color Review](https://color.review/check/FEDC2A-5A3B5D): Find accessible color combos, which is based on text+background contrast and font size.
- [Colorblind Web Filter](https://www.toptal.com/designers/colorfilter): See a website through different types of colorblind eyes.
- [Material Design](https://material.io/design/foundation-overview): Solid resource to consult for foundational web design guidelines. Answers the questions:
  - "What kind of UI elements are commonly used?"
  - "How might I lay out a web page?"
  - "How should elements be spaced out?"
  - "How does the shape of each element express the hierarchy of the page?"
- [Basic web inspector tutorial](https://blog.devmountain.com/how-to-use-inspect-element-jump-into-what-makes-a-web-page-tick/): I use the web inspector to do simple experimentation of page layout, colors, and fonts on an existing website.
- [Typography.js](https://kyleamathews.github.io/typography.js/): Use the toolbar on the right side to test out combinations of fonts, vertical rhythm, and other typographic parameters. We use this framework internally, so we can adapt parameters tested there directly.

## Miscellaneous Guidelines
- Start designs in grayscale (or minimal coloring) when possible. When getting conceptual or functional feedback, use only black/white/gray so that your audience isn't distracted by colors but focuses on the shapes and concepts instead. Then later on, when the concept is solid, add color.
- Everything must ultimately be vector rather than raster. All logos, icons, and design prototypes should be vector `.svg` files. For the final product, this is necessary. For prototypes that need evaluation and feedback, using grayscale vectors reduces distractions. I use raster (like drawings on paper) for initial drafting/sketching before any phases of feedback.
- When possible, bring many different prototypes (and past versions of your favorites) to feedback sessions for your collaborators to be able to compare. This gives them more opportunities to give constructive feedback, because they can say "Well, I like this part of this one and that part of that one," etc.
- A web logo should be easily simplified into an icon, for use as a favicon or mobile app icon. This means no more than 3 colors, less intricacy, and high recognition (i.e. specific).
- Generally avoid using icons where possible, because using text is often clearer. However, if you must use an icon, then prefer to use the Material Design collection of [`react-icons`](https://react-icons.github.io/react-icons/icons?name=md), and prefer to pair it with a label. We prefer Material Design icons simply because there is a large selection of them, providing us with a consistent aesthetic.
- Always make a mobile design, and keep low resolution devices in mind for any design. Plenty of Cherokee folks have limited internet or device access and may be restricted to a mobile device. The majority of web access in general is now on mobile devices, especially among poorer groups in the U.S., so excluding a mobile design could ultimately be a discriminatory practice.