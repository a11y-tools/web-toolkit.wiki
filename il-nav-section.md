## Accessibility Issues

1. If it is going to follow the Disclosure Navigation Menu design pattern, it seems to be missing the following:
    * `button` element or `button` role for the menu buttons
    * `aria-controls` attribute that references the menu container the button is associated with
    * `aria-expanded` attribute that indicates expanded state of the associated menu
1. In the menus and submenus, use of `aria-current` to indicate the current page. (Not sure if this is being used, as I was unable to find an example to inspect.)

References:
* [Navigation sections](https://cdn.brand.illinois.edu/toolkit/dev/examples/components/navigation/sections/index.html)
* [Example Disclosure Navigation Menu | WAI-ARIA Authoring Practices 1.2](https://w3c.github.io/aria-practices/examples/disclosure/disclosure-navigation.html)