## Node formatting (ui_draw.c)

* display_format &lt;format string>  
Defines how each node is displayed. The format string syntax is:
  * spaces: literal spaces
  * `i`&lt;width>: indents the specified width in characters
  * `-`: inserts a bullet
  * `d`: inserts the actual node data
  * `x`&lt;width>: reserved  
  A typical format string is `i4- d`.
* bullet_leaf &lt;string>  
The format for entries with no sub-entries.  
Example: `  *`
* bullet_parent &lt;string>  
The format for entries with unexpanded sub-entries.  
Example: `  +`
* bullet_parent_expanded &lt;string>  
The format for entries with expanded sub-entries.  
Example: `  -`
* bullet_todo_parent_undone &lt;string>  
The format for unchecked to-do entries with sub-entries.  
Example: `[ ]`
* bullet_todo_parent_done &lt;string>  
The format for checked to-do entries with sub-entries.  
Example: `[X]`
* bullet_todo_leaf_undone &lt;string>  
The format for unchecked to-do entries with no sub-entries.  
Example: `[ ]`
* bullet_todo_leaf_done &lt;string>  
The format for checked to-do entries with no sub-entries.  
Example: `[X]`

New in 1.9.20:
* bullet_textleaf &lt;string>  
The format for text entries with no sub-entries.  
Example: `t *`
* bullet_textparent &lt;string>  
The format for text entries with collapsed sub-entries.  
Example: `t +`
* bullet_textleaf &lt;string>  
The format for text entries with expanded sub-entries.  
Example: `t -`