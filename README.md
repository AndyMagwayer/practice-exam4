# practice-exam4

## Keep testimonial text and attribution from colliding

The `.story-undertitle` in [main.css](practice-startkit/styles/main.css) has 76px fixed height including 20px top padding under the border-box reset. The following `.story-subtitle` has its own fixed 28px height. If the quote wraps to more lines, those allocated boxes do not grow with the text. Check both text boxes with enlarged font size; allow the content to set their heights before moving the portrait or logo.
