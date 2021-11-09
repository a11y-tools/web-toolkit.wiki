## Accessibility Issue

Since `il-accordion` is a CSS class, authors will be able to use `aria-labelledby` or `aria-label` on the container element as needed. Perhaps the documentation for `il-accordion` should point out the following:

1. When there are two or more `il-accordion` container elements on a page, use an `aria-labelledby` value pointing to a `heading` element or possibly use an `aria-label` attribute (when the visual context makes the purpose of the accordion clear), so that screen reader users will be able to distinguish among them.

2. When an `il-accordion` element has a significant amount of content and may not be easily findable (e.g. requires a lot of scrolling), should it render as a `section` element with an `accessible name`, which would effectively make it a `region` landmark?

References:

* [Accordion / Details](https://cdn.brand.illinois.edu/toolkit/dev/examples/stylesheets/accordion/index.html)

## Design Notes

1. Because `il-accordion` is a container for a group of `details` elements, should there at least be an option for the visual styling to more clearly indicate this relationship, by placing a border around the container itself? 
    * Stylistically, this would probably mean "collapsing" some or many of the internal borders.
    * For an example, see [Accordion Example | WAI-ARIA Authoring Practices 1.2](https://w3c.github.io/aria-practices/examples/accordion/accordion.html).
    * Note also the focus styling for what would be, in our case, the `summary` element text.
