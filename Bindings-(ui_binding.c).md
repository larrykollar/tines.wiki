# Bindings (ui_binding.c)

Editing bindings and contexts.

## Commands

* bind <key> <action>  
Creates a keybinding in the current context.
The virtual key `..` adds actions to the last-defined key,
allowing a single key to perform multiple actions.
Each context may have up to 255 key bindings.

* context <name>  
Switches to the named context.
The predefined contexts are
**main**, **nodeedit**, **lineedit**, and **confirm**,
and are described below.

The following are virtual commands that are actually executed in ui_edit.c
unless noted otherwise.

* backspace  
Moves the cursor back one space.
* bkill_word  
Deletes the word to the left of the cursor.
* bol  
Moves to the beginning of the entry.
* bottom  
Moves to the last sibling of the current entry.
* bskipword  
Moves the cursor back one word.
* cancel  
Cancels edit mode without saving changes.
* command \<param>  
(executed in evilloop.c)
Executes \<param> as a CLI command.
* complete  
Outputs possible completions of the partially-entered command or variable name.
* confirm \<text>  
Confirms the action.
* delete  
Deletes the character under the cursor.
* down  
Moves the cursor or the selection down.
* eol  
Moves to the end of the entry.
* ignore  
Ignores the current input.
Can be used to bind a key you want silently ignored.
* join  
Combines the subsequent entry with the following entry.
* kill_line  
Deletes the line under the cursor.
* kill_to_bol  
Deletes all the text from the cursor to the beginning of the entry.
* kill_to_eol  
Deletes all the text from the cursor to the end of the entry.
* kill_word  
Deletes the word under the cursor.
* left  
Moves the cursor or the selection left.
* pagedown  
Moves down a page of entries.
* pageup  
Moves up a page of entries.
* quit  
(executed in evilloop.c)
Quits without saving.
* right  
Moves the cursor or the selection right.
* skipword  
Moves to the next word.
* split  
Splits the entry at the cursor position.
* top  
Moves to the topmost sibling of the current entry.
* unbound  
Displays an error message for keys not bound to another action.
* up  
Moves the cursor or the selection up.

## Contexts

Tines pre-defines four contexts.
You can define up to a total of 16.

* main  
The primary context for navigating through the tree.
* confirm  
Used for confirming a user action (such as deleting).
* nodeedit  
Used for editing a node.
* lineedit  
Not currently used.
