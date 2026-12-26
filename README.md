# practice-exam4

## Check the testimonial portrait when the viewport changes

The testimonial `.story .container .woman` in [practice-startkit/styles/main.css](practice-startkit/styles/main.css) is absolutely positioned at `right: 279px` with a negative top margin, while the dark `.story .container` has no declared positioning context. The portrait is therefore not reliably anchored to the card itself. Compare its right edge with the card at two desktop widths before moving the quote; use a local positioning context or normal-flow columns when adapting it.
