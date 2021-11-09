## Accessibility Issues

The focus styling for the `details / summary` element could be more visually pronounced. If background highlighting is the only indicator, this will probably not work in high contrast mode.

Here is how it currently works:

[Accordion / Details](https://cdn.brand.illinois.edu/toolkit/dev/examples/stylesheets/accordion/index.html)

### Suggestions

* Note the focus styling in the [Accordion Example | WAI-ARIA Authoring Practices 1.2](https://w3c.github.io/aria-practices/examples/accordion/accordion.html). 
* Visually, this seems to be a better practice for indicating focus, i.e., go beyond the hover styling and put a special `focus border` around the item with focus.
