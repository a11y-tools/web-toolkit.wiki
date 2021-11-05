## Accessibility Issues

Web Component: [`<il-breadcumbs>`](https://github.com/web-illinois/toolkit/wiki/il-breadcrumbs)

Dev Codepen: https://codepen.io/il-toolkit/pen/BaRXRNM

### Source Code
```
<il-breadcrumbs title="You are here">
  <il-breadcrumbs-page href="/">Home</il-breadcrumbs-page>
  <il-breadcrumbs-page href="#">Major section</il-breadcrumbs-page>
  <il-breadcrumbs-page href="#">Minor section</il-breadcrumbs-page>
  <il-breadcrumbs-page current href="#">Current page</il-breadcrumbs-page>
</il-breadcrumbs>
```

### Rendered Shadow DOM Code
```
...
   <li class="">
      <!--?lit$245040032$-->
      <a href="/">
        <!--?lit$245040032$-->
        <slot>
          #text reveal
        </slot>
      </a>
      <span class="separator" aria-hidden="true">
        <!--?lit$245040032$-->
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 320 512">
          <path d="M285.476 272.971L91.132 467.314c-9.373 9.373-24.569 9.373-33.941 0l-22.667-22.667c-9.357-9.357-9.375-24.522-.04-33.901L188.505 256 34.484 101.255c-9.335-9.379-9.317-24.544.04-33.901l22.667-22.667c9.373-9.373 24.569-9.373 33.941 0L285.475 239.03c9.373 9.372 9.373 24.568.001 33.941z">
          </path>
         </svg>
      </span>
    </li>
    Home
...
</il-breadcrumb>
```

## Accessibility Considerations
* Is a `nav` landmark region defined?  If so can it have an accessible name, with a default value of "Breadcrumbs".
* Doesn