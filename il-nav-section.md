## Accessibility Issues

1. In order for the `il-nav-section` component to follow the Disclosure Navigation Menu design pattern, the following ARIA role and attributes need to be added:
    * `button` element or `button` role for the menu buttons
    * `aria-controls` attribute that references the menu container the button is associated with
    * `aria-expanded` attribute that indicates expanded state of the associated menu
1. Also, in the menus and submenus, the `aria-current` attribute should be used to indicate the current page. (I believe this is already in place, but was difficult to verify based on the test case examples.)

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