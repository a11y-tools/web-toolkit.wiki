## Button pointer icon (a.k.a. chevron) directions have different semantics across components

1. The button pointer (chevron) icons in the menu buttons point `up` when expanded and `down` when collapsed, but in a `details / summary` widget, they point `right` when collapsed, and `down` when expanded.
    * Thus the direction of the `down` pointer in a menu button has the opposite meaning of the direction in the `summary` button.
    * Should the visual semantics be standardized, as in the
[Accordion Group Example | WAI-ARIA Authoring Practices 1.2](https://raw.githack.com/w3c/aria-practices/accordion-step-example/examples/accordion/accordion-group.html). (Note: this is a pull request, but looks like it will be accepted.)

2. If the above were implemented, this would leave the `right-pointing chevron` idiom to mean "this is a link and will take you to another page".
