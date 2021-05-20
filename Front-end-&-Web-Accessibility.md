Accessibility has proven to be the largest sticking point for developers getting oriented on the front-end of this project.

## Building Accessible Components

In general, we use [Reakit](https://reakit.io) to build accessible React components.
Reakit has several granular building blocks that handle basic accessibility concerns like focus management and screen-reader labeling.
It also has higher level building blocks for things like [modal dialogs](https://reakit.io/docs/dialog/), [tab panels](https://reakit.io/docs/tab/), and [menus](https://reakit.io/docs/menu/) that are immediately more accessible than what we might build from scratch.

## Styling and Events

You may run into scenarios where a particular interaction could be implemented using either JavaScript or purely with CSS.
A good mantra to follow is:

> If it *can* be done with CSS, then it *should* be done with CSS.

We stick to this philosophy because CSS is wicked fast and [linaria](https://github.com/callstack/linaria) provides us with powerful styling tools that incurs no runtime performance loss compared to vanilla CSS.
Look [here](https://github.com/callstack/linaria#syntax) to get a basic feel for how styling with linaria works.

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

## Icons

We generally avoid using icons where possible.
However, if you must use an icon, then prefer to use the Material Design collection of [`react-icons`](https://react-icons.github.io/react-icons/icons?name=md).
We prefer Material Design icons simply because there is a large selection of them, providing us with a consistent aesthetic.
