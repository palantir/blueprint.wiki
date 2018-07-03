### 1. Is there support for mobile browsers?

Blueprint was designed from the ground up for desktop applications. It has not been tested thoroughly on mobile web browsers (iPad works ok). We have played around with the idea of more robust mobile support, but this is unlikely to happen soon and would likely require significant work. We'll write up a proposal RFC as a Github issue if this stance changes.

### 2. Do I need to write TypeScript to consume Blueprint?

No, you can consume Blueprint with any flavor of JavaScript. Of course, you'll get a better development experience if you _do_ use TypeScript&mdash;autocompletion, in-editor props validation & docs, the works!

![image](https://cloud.githubusercontent.com/assets/723999/20248759/bdbae87c-a9b8-11e6-8008-8f88a60d23cd.png)

### 3. Can I use Blueprint with another UI view library like Angular, Vue.js, etc?

Yes! The components are built using React, but their APIs can be accessed using vanilla JavaScript. See the [getting started guide](http://blueprintjs.com/docs/#blueprint/getting-started.vanilla-js-apis) for more information.

### 4. What about CSS-in-JS and inline styles?

Blueprint ships with a traditional global CSS stylesheet for a few reasons:

- Tooling for inline styles is pretty nascent (as of 2016, there is no clear standard for CSS in JS), while Sass and Stylelint are great tools we loved using.
- Regular CSS is easier for developers to override and theme&mdash;this is especially important when authoring a _library_ instead of an _application_. We have some use cases where we want to allow consumers to do this _after_ build time, which is cumbersome to do with inline styles that are applied in an application's JS bundle.

Additional notes:

- This approach doesn't prevent you from using inline styles for _your own_ application built on top of Blueprint.
- We've generally been able to circumvent CSS class name collision issues with proper namespacing.
- That said, we are considering something like [CSS Modules](https://github.com/css-modules/css-modules) for future major versions of Blueprint. There are also other approaches we might consider as per the discussion in [#248](https://github.com/palantir/blueprint/issues/248), but it's not a high priority at the moment.

### 5. Does Blueprint support server-side rendering?

Update (Dec 13 2016): Blueprint components now support SSR / isomorphic rendering as of `@blueprintjs/core` v1.4.0. Please file issues if you notice any regressions in SSR support. Original issue [#131](https://github.com/palantir/blueprint/issues/131).

### 6. How do I disable / minimize CSS transitions on components?

Overlay components support a `transitionDuration` prop that determines how long the transition runs. By setting `transitionDuration={1}` you can cut any transition short.

Also check out [`<Popover minimal>`](http://blueprintjs.com/docs/#core/components/popover.minimal-style) on the docs.