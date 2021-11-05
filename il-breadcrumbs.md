## Accessibility Issues

Web Component: [`<il-breadcumbs>`](https://github.com/web-illinois/toolkit/wiki/il-breadcrumbs)

Dev Codepen: https://codepen.io/il-toolkit/pen/BaRXRNM

### Source Code
```
<il-section-nav>
      <h3>
        <a href="#">Programs of Study</a>
      </h3>
      <ul>
        <li>
          <a href="#">Undergraduate Degrees</a>
          <ul>
            <li>
              <a href="#">Animal Sciences Major</a>
              <ul>
                <li>
                  <a href="#" id="link">Companion Animal Equine Science Active Page</a>
                </li>
                <li>
                  <a href="#">Food Animal Production and Management</a>
                </li>
                <li>
                  <a href="#">Science, Pre-Veterinary, and Medical</a>
                </li>
              </ul>
            </li>
            <li>
              <a href="#">Computer Science &amp; Animal Science</a>
            </li>
            <li>
              <a href="#">Some Third Thing</a>
            </li>
          </ul>
        </li>
      </ul>
    </il-section-nav>
```

### Rendered Shadow DOM Code
```

```

## Accessibility Considerations
* Is a `nav` landmark region defined?  If so can it have an accessible name, with a default value of "Breadcrumbs".
* Doesn