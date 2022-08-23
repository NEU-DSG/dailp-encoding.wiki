## Accessible Design

Accessibility has proven to be a sticking point for developers getting oriented on the front-end of this project. Accessibility is commonly overlooked or insufficient partly because it has a broad definition: easy to access and use for people of all abilities. On the web, basic things to consider are using [the relevant ARIA tags](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA), making all information/functionality accessible by both keyboard and mouse, and ensuring high contrast. For designing accessible web UI, check out [this list of resources and tips](https://github.com/NEU-DSG/dailp-encoding/wiki/Web-Design-Resources).

Some tips:
- [Avoid tooltips unless you really need them](https://sarahmhigley.com/writing/tooltips-in-wcag-21/). When you do use tooltips, make sure they provide only supplementary info.

## Accessible Implementation
In general, we use [Reakit](https://reakit.io) to build React components.
Reakit has several granular building blocks that handle basic accessibility concerns like focus management and screen-reader labeling.
It also has higher level building blocks for things like [modal dialogs](https://reakit.io/docs/dialog/), [tab panels](https://reakit.io/docs/tab/), and [menus](https://reakit.io/docs/menu/) that are immediately more accessible than what we might build from scratch.

### Styling and Events

You may run into scenarios where a particular interaction could be implemented using either JavaScript or purely with CSS.
A good mantra to follow is:

> If it *can* be done with CSS, then it *should* be done with CSS.

We stick to this philosophy because CSS is wicked fast and [vanilla-extract](https://vanilla-extract.style/) provides us with powerful styling tools that incur no runtime performance loss compared to vanilla CSS.
[Look here](https://vanilla-extract.style/documentation/styling-api/) to get a basic feel for how styling with vanilla-extract works.

### Hover

If you need to style an element based on its hover state, use the CSS `:hover` selector.
However, most importantly, *always* use the [hover media query](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/hover) along with it.
Any hover styling you have should look something like this:

```css
@media (hover: hover) {
  a:hover {
    background: yellow;
  }
}
```

This prevents weird styling behavior on mobile, where using `:hover` without the media query would result in such styles being applied when you tap an element.
Generally speaking, this isn't what we want and leaves users with the impression that there's an emulated mouse controlled by their taps.
Instead, we want our default styles to always apply on devices which don't have hover capabilities, like mobile devices.
Then, on those that *do*, like the desktop, we have specialized `:hover` styles.

## React Context

When creating a new React context to store global state, there are a few guidelines to consider.

- Put the context object in a new file and call it `XContext` where X names the state, along with a provider component `XProvider` and one or more hooks that allow components to consume/affect the state.
- Never export `XContext` itself, put all direct usage of it in the same file.
- If the context interacts with an external system like cookies, local storage, or a 3rd party API then encapsulate as much direct usage of that system into the provider itself to avoid leaking implementation details.
