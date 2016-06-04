## Messages (ui_overlay.c)

* helptext &lt;help for context>  
Defines the help text for the current context.  
The character `|` alternates between the menuitem and the menutext styles.  
`||` is the escape sequence for a single pipe.
* status [-c|--clear] &lt;message>  
Adds &lt;message> as the newest status line.  
Use `-c` or `--clear` to clear all pending status messages off the screen.
* echo [-c|--clear] &lt;message>  
Alias for `status`.
