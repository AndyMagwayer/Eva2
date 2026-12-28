# Eva2

## Let the hero illustration shrink independently

The left `.hero-content` in [main.css](practice-startkit/styles/main.css) has a 720px width and its paragraph a 580px width. The sibling image has no explicit responsive sizing rule. At smaller preview widths, inspect both flex children rather than shrinking only the headline. For a responsive adaptation, cap image width at its available space and permit the left panel to shrink or stack.
