## Accessibility Issues

1. When there are two or more `il-accordion` elements on a page, is there a way to indicate an `aria-labelledby` value pointing to a `heading` element for each of them?

2. When an `il-accordion` element has a significant amount of content and may not be easily findable (e.g. requires a lot of scrolling), should it render as a `section` element with an `accessible name`, which would effectively make it a `region` landmark?

3. The focus styling could be more visually pronounced. Not sure if just background highlighting will work in high contrast mode.
    * Note the focus styling in the [Accordion Example | WAI-ARIA Authoring Practices 1.2](https://w3c.github.io/aria-practices/examples/accordion/accordion.html). 
    * From my perspective, this seems to be a better practice for indicating focus (i.e., go beyond the hover styling and put a special `focus border` around the item with focus).

References:

* [Accordion / Details](https://cdn.brand.illinois.edu/toolkit/dev/examples/stylesheets/accordion/index.html)

## Design Notes

1. Because `il-accordion` is a container for a group of `details` elements, should there at least be an option for the visual styling to more clearly indicate this relationship, by placing a border around the container itself? 
    * Stylistically, this would probably mean "collapsing" some or many of the internal borders.
    * For an example, see [Accordion Example | WAI-ARIA Authoring Practices 1.2](https://w3c.github.io/aria-practices/examples/accordion/accordion.html).
    * Note also the focus styling for what would be, in our case, the `summary` element text.
