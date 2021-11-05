## Accessibility Issues

Web Component: [`<il-breadcumbs>`](https://github.com/web-illinois/toolkit/wiki/il-breadcrumbs)

Dev Codepen: https://codepen.io/il-toolkit/pen/BaRXRNM

### Source Code
```
<il-breadcrumb title="You are here">
  <il-breadcrumbs-page href="/">Home</il-breadcrumbs-page>
  <il-breadcrumbs-page href="#">Major section</il-breadcrumbs-page>
  <il-breadcrumbs-page href="#">Minor section</il-breadcrumbs-page>
  <il-breadcrumbs-page current href="#">Current page</il-breadcrumbs-page>
</il-breadcrumbs>
```

### Rendered Shadow DOM Code
```

```

## Accessibility Considerations
* Is a `nav` landmark region defined?  If so can it have an accessible name, with a default value of "Breadcrumbs".
* Doesn