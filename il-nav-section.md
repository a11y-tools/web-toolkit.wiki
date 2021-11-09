## Accessibility Issues

1. If it is going to follow the Disclosure Navigation Menu design pattern, it seems to be missing the following:
    * `button` element or `button` role for the menu buttons
    * `aria-controls` attribute that references the menu container the button is associated with
    * `aria-expanded` attribute that indicates expanded state of the associated menu
1. In the menus and submenus, use of `aria-current` to indicate the current page. (Not sure if this is being used, as I was unable to find an example to inspect.)

### Example: Updated with ARIA role, property and state

```
<il-nav-section id="section-1">
  <a id="link-1" href="#" slot="label" role="button"
     aria-controls="list-1" aria-expanded="true">Link 1</a>
  <ul id="list-1" class="il-subnav">
    <li>
      <a id="link-1A" href="/tests/success.html">Link 1A</a>
    </li>
    <li>
      <a id="link-1B" href="/tests/success.html">Link 1B</a>
    </li>
    <li>
       <a id="link-1C" href="/tests/success.html">Link 1C</a>
    </li>
  </ul>
</il-nav-section>
```

### References
* [Navigation sections](https://cdn.brand.illinois.edu/toolkit/dev/examples/components/navigation/sections/index.html)
* [Disclosure Pattern | WAI-ARIA Authoring Practices 1.2](https://w3c.github.io/aria-practices/#disclosure)
* [Disclosure Navigation Menu Example | WAI-ARIA Authoring Practices 1.2](https://w3c.github.io/aria-practices/examples/disclosure/disclosure-navigation.html)