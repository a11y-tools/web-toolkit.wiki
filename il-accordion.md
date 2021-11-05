## Accessibility Issues

1. When there are two or more `il-accordion` elements on a page, is there a way to indicate an `aria-labelled-by` value pointing to a `heading` element for each of them?

2. When an `il-accordion` element has a significant amount of content and may not be easily findable (e.g. requires a lot of scrolling), should it render as a `section` element with an `accessible name`, which would effectively make the `section` elements a `region` landmark?

## Design Notes

1. Because `il-accordion` is a container for a group of `details` elements, should there at least be an option for the visual styling to more clearly indicate this relationship, by placing a border around the container itself? (Stylistically, this would probably mean "collapsing" some or many of the internal borders.)
