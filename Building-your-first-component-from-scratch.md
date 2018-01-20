This guide will take you through the creation of a minimal Twig Component.

## Getting started

After ensuring that [Node](https://nodejs.org/en/download/) is installed locally, run the following commands:

```bash
$ mkdir example && cd example
$ npm init # Use defaults when prompted
$ npm install --save twig-components
$ npm install -g webpack
$ touch components.js index.html
```

Now you have an example project with `twig-components` installed as a dependency.

## Scaffolding a component

Let's make a new component inside of `components.js`. We'll start with minimal scaffolding:

```js
import TwigBase from 'twig-components/twig-base';

class MyComponent extends TwigBase {
  static get observedAttributes() {
    return ['text'];
  }

  getTemplate() {
    return '{{ text | escape }}';
  }
}

customElements.define('my-component', MyComponent);
```

From top to bottom, here's what each chunk of code does:

```js
import TwigBase from 'twig-components/twig-base';

class MyComponent extends TwigBase {
```

Import and extend the base component with our own. This is using ES6 syntax, expecting `'twig-components'` to be resolved from `./node_modules/twig-components/index.js`.

```js
  static get observedAttributes() {
    return ['text'];
  }
```

`observedAttributes` is a method defined in the [Custom Elements specification](https://w3c.github.io/webcomponents/spec/custom/) which defines what attributes our component accepts. When observed attributes change, the component's Twig template is re-rendered. The base component also uses this method to know what attributes should be passed as context to your Twig tempalte.

```js
  getTemplate() {
    return '{{ text | escape }}';
  }
```

`getTemplate` returns a Twig template that's used to populate your element's Shadow DOM. The template is compiled using [Twig.js](https://github.com/twigjs/twig.js), which implements most of Twig's basic syntax. Note that dashes in attribute names are replaced with underscores when passed to your template (i.e. `foo-bar` becomes `foo_bar`).

```js
customElements.define('my-component', MyComponent);
```

This line registers the `MyComponent` class as what's responsible for the `my-component` tag. Once this is called, all existing and new instances of `my-component` in the DOM will by rendered by your component.

## Styling your component

All Twig Components use the [Shadow DOM](https://developer.mozilla.org/en-US/docs/Web/Web_Components/Shadow_DOM) by default, which means that the HTML output by your Twig template will not be affected by parent document styles. As a result of this, any style tags in your Twig template will be encapsulated, only applying to the rest of the Shadow Root. For example, this template will only style the `p` tag output by the template, and no document-level styling will ever change the color of the tag.

```js
  getTemplate() {
    return '<style>p { color: red; }</style><p>{{ text | escape }}</p>';
  }
```

## Bundling your component

Now that your component is written, you can bundle it with Webpack. Run this command:

```bash
webpack components.js components.bundle.js
```

This will bundle all of Twig.js and the base component into one file, `components.bundle.js`. If your site is using multiple Twig Component libraries, you should probably create a custom Webpack configuration that treats Twig.js as an external dependency. This keeps your bundled files small, and lets users control the version of Twig.js they're using with your components.

## Using your component

To use your component, just include `components.bundle.js` in any HTML page and start writing `my-component` tags. For example, let's put the following into your index.html file:

```html
<script src="./components.bundle.js"></script>

<my-component text="Hello, World!"></my-component>
```

When opened in a modern browser (Chrome or Firefox nightly), you should see the text "Hello, World!" on your page. You're all done making a basic Twig Component! 🎉🍃

This is great as an example, but if you have more advanced needs like SASS compilation, legacy browser support, and server side rendering, it's recommended that you use the [Twig Components Webpack generator](https://github.com/mortenson/generator-twig-components-webpack).

I would also suggest reading through the [Mozilla Web Components documentation](https://developer.mozilla.org/en-US/docs/Web/Web_Components), to become more familiar with Web Component concepts.
