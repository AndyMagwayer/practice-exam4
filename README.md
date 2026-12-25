# practice-exam4

## Target the actual brand description paragraph

The [CSS](practice-startkit/styles/main.css) styles `.increases p`, but in [index.html](practice-startkit/index.html) each Brands/Marketers/Web designers description is a sibling of `.increases`, not its child. Those paragraph declarations cannot match the description. Inspect the selected paragraph's matched rules and use a selector for the actual card description, such as `.brands > p`, if extending the layout.
