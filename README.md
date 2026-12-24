# Eva2

## Preserve visible keyboard focus in the trial form

[normalize.css](practice-startkit/styles/normalize.css) removes outlines on both input and button elements. The hero form in [main.css](practice-startkit/styles/main.css) adds a static input border but does not distinguish keyboard focus. When reusing this form, Tab from the header actions into the email field and trial button, and supply a visible `:focus-visible` style for both controls.
