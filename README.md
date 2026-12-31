# Eva2

## Keep the inline headline highlight attached to its text

The `.hero .hero-title span` rule in [main.css](practice-startkit/styles/main.css) uses 10px padding around the inline highlighted phrase. If that phrase wraps into two lines, inline box fragments may no longer look like one continuous highlight, and vertical padding can paint close to adjacent lines. Test a narrow preview and a longer translation; choose enough line height and, if a separate highlight on each line is desired, consider `box-decoration-break: clone`.
