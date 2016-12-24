# Introduction

Tines is an outliner, a planner, an organizer, and a notebook. The user interface is very flexible and easy to customize. It is based on the old _hnb_ (hierarchical notebook) software, originally written and maintained by Øyvind Koläs. Larry Kollar (lkollar@gmail.com) currently maintains Tines.

You can use Tines for:

* **Outlining**: Brainstorm stories, documents, and blog posts.
    Create outlines from scratch or import OPML files
    from other outliners or mind-mapping software,
    export OPML, HTML, Markdown, and a variety of other formats to
    continue your work.
    Use the alternate OPML-specific mode to default to OPML.
    Mark entries as text or notes to distinguish them from headings.
* **Planning**: Keep your calendar and to-do lists together, and jump to
    today&rsquo;s agenda at the drop of a menu selection.
* **Organizing**: Your calendar, outlines, project notes, all
    in one place.
* **Note keeping**: Whether it's research notes for your
    next paper or book, ideas for your patio, or payment info you access
    constantly, Tines can help you keep it together.
    Open URLs and email addresses with a keystroke.
    Search, sort, and even randomize items.

If you want Tines to do things a different way, you're in control. A
single text file defines all the keystrokes and menus. Customize Tines to make
it work just how you like.

A more powerful way to use Tines is to keep all your working outlines, project notes, and calendar entries in a single file. If you do not specify a file name when starting Tines, it uses `.tines` in your home directory.

* [[Quick Start]]
* [[Using Tines]]
* [[Developer Info]]
* [[Known Bugs]]

## How Do I…

**…open a file besides the default `.tines` file?**  
At the shell prompt, type `tines [file]` to open a file in the default _hnb_ format.

To open an OPML file, type `tines --opml [file]`.
Alternatively, use the `topml` shell script to open an OPML file and use a special set of menus.

**…export only part of an outline?**  
Move to the entry you want to export, press **Esc** to bring up the menu, then select **Export Branch** from the File menu. Then follow the directions.

**…move stuff around?**  
To promote or demote an entry (and any on the same level that follow it), press **&lt;** or **>**.

To move an entry (and its sub-entries, if any) up or down within the same level, press **Shift-up** or **Shift-down** (this doesn't work on all keyboards). To move an entry anywhere in the outline, press **Ctrl+G** (Grab). Use the arrow keys to move the entry, and press **Return** to finish (or **Esc** to cancel).

**…hide or see parts of an outline?**  
To expose the next level of sub-entries, move to the entry and press **+**. This may not expose "grandchildren" entries.

To hide sub-entries, press **-**.

To expand or hide all sub-entries, press **Esc** to open the menu, move to the **Entry** menu, and select **Expand Subtree** or **Collapse Subtree**.

To expand the entire outline, press **Esc** to open the menu, move to the **Entry** menu, and select **Expand All**.

**…differentiate between heading and text entries?**  
To toggle an entry between text and normal modes, press **F3**.
Text entries have a "t" next to the bullet.

**…set up a to-do list?**  
To make an entry a to-do item, press **Ctrl+T**.
To-do items have a checkbox in place of a bullet.
Press **Ctrl+T** again to remove the checkbox.

To mark a to-do entry as done, press **Ctrl+D**.

The Planner menu has pre-defined checklists.

**…set up a tickler file?**  
Move to the place you want to put the tickler,
usually under the Planner entry at the top,
and select Add Year from the Planner menu.
Tines prompts you for the year,
then you should see a "*year* Calendar" entry
with months and days as sub-entries.

Add reminders, events, and similar info under the day you want.
To check your day's entry, select Today's Agenda from the Planner menu.
You can also do this as a shell command:

    tines -e 'today' 'go right' 'ls'

You could set this up as a daily *cron* job to send your agenda to your email.

**…set up a time tracker?**  
Move to the place you want to put the tracker
(you might want to create an entry under the Planner entry).
Press **F5** to open the command line, and type:

`insert_cal` *month* *year* `-t`

Where *month* is 1-12, and *year* is the four-digit year.
This creates a single monthly entry; the `-t` option
adds hourly entries under each day.

**…get my outline into Scrivener?**  
First, export your outline (or the branch you want) as OPML.
Open or create a Scrivener project, then select Import -> Files from the File menu.
Navigate to your exported OPML file and open it.
Scrivener adds the outline to your project, one file per entry,
preserving the hierarchy of your entries.
If you have added `_note` attributes, that data appears in the synopsis (and optionally, as text).

If you want details, I wrote a couple of blog posts. See
[Tech Tuesday: Getting Your Outline into Scrivener (part 2)](http://farmanor.blogspot.com/2016/08/getting-your-outline-into-scriv2.html)
for a longer description.

Alternatively, you can open the File menu and use "Export->XSLT"
to export as Markdown and import that into Tines.
You may prefer this method if you have a lot of text entries,
or plan to use Scrivener's MultiMarkdown facilities.

**…get my outline into a word processor?**  
Again, export your outline (or the branch you want) as OPML or Markdown.
Use the free [Pandoc](http://pandoc.org/) tool to convert to RTF,
a format understood by most word processors.

**…support Tines?**  
Instead of just tossing money my way, you could buy my books instead.
The eBooks are cheap, free to $3, and you get something to read for your money!
Write a nice review, if you like.

Amazon: http://amazon.com/author/larrykollar  
Smashwords: https://www.smashwords.com/profile/view/lkollar  
My blog (links to all stores): http://farmanor.blogspot.com/p/my-ebooks.html

## Roadmap

When I started listing all the updates I wanted from *hnb*
after fixing the 64-bit issue, I realized I'd need a more
organized approach. Maybe I'll get a little help.

These items are in no particular order or priority. If you
want to pick one up and do it, no matter where it is in
the roadmap, that would be great. (I would particularly like
to have UTF-8 support as soon as possible, but I'm not sure
my coding skills are up to the job right now.)

There may be a segfault or two still lurking
in lesser-used corners of the program.
Reports are welcome, patches are cherished.

**1.10 (YOU ARE HERE)**
Bug fixes (including several I introduced while trying to clean things up) and lots of new features:
* Bug fix: Tines (and _hnb_ before it) would not open files specified on the command line that contained spaces.
* Import and export commands now use glob() to expand tilde (e.g. ~/Dropbox/shared.opml).
* `?` displays help strings for each command now. You can get a very rough quick reference by typing the following at a shell prompt: `tines -e '?' show_vars`
* All help strings have been completed and cleaned up.
* New command: `stop` (suspends Tines and returns to shell). The default rc file remapped **Ctrl-Z** to suspend Tines.
* New command: `today`. If you have inserted a yearly calendar (using "Add Year" in the Planner menu), this command locates today's entry and expands all sub-entries to show your daily agenda. You can use this from the shell prompt: `tines -e today 'go right' ls` prints your agenda on stdout.
* Enhancement to `insert_cal`: The -t option inserts workday hourly entries for each day. The logic was already in the _hnb_ code, but not activated. You can use this to plan your day or track hours worked on projects.
* New commands: `export_hnb_branch`, `export_opml_branch`, `export_xml_branch` — exports _only_ the selected entry plus all sub-entries. This differs from the original export commands in that those commands export everything in the current level and below (required to save an entire file).
* New variable: `pid` — contains the process ID for this instance of Tines. This can be used to create temporary files.
* New feature implemented in `.tinesrc`: "Export->XSLT" — exports the current branch to a temporary file and runs `xsltproc` on it. This release includes XSLT files to transform to `groff -ms` and Markdown formats. (Obviously, this feature requires you to have xmllib and xsltproc installed.)
* **Primary feature**: "make install" creates a share directory, `/usr/local/share/tines` by default. This directory contains default database and rc files, XSLT files for the "Export->XSLT" feature, and alternate rc files and snippets. If this directory exists and is populated, it pulls default files from here (cut-down versions are still embedded in the executable just in case). Contributed rc and database files will go here as well. (Anyone want to share their translated menus?)

**1.9.19 - 2.0**:
* finish renaming (`.hnb` to `.tines`, for example) (_complete_)
* rewrite/expand the documentation ("complete" in that all current features have at least some documentation)
* Planner menu (_complete_)
* new "text" type to mark paragraphs (_complete_)
* new command: `export_branch` (_complete_ in 1.10 for XML-based formats. New commands are: `export_hnb_branch`, `export_opml_branch`, and `export_xml_branch`. The original export commands export everything on the current level, thus requiring new commands.)
* new command: `stop` (put the process in the background) (_complete_ in 1.10)
* move `tutorial.inc`, etc. into /usr/local/share/tines (_complete_ in 1.10)
* new command: `insert_above` (insert new node above current) (we have a working substitute for now, using key bindings - use **Ctrl-B** to insert above)
* Test cases (In progress)
* automated test suite
* UTF-8 friendly
* improved OPML support (preserving &lt;head> elements, map _hnb_ attributes to OPML `type` attribute)
* new commands: `add_int` and `add_str` for user-defined variables
* modify `att_list` to add an option for showing _only_ attributes (not text)
* new command: `menu_toggle` to toggle boolean variables
* implement mouse support in curses
* packages (OSX, deb, rpm)
* new commands: `alert` (dialog box with OK button), `choice` (dialog box with two buttons), `querybox` (similar to `query` but using a text entry dialog)
* alternate rc file for OPML (for anyone who doesn't want to wait for 2.0) (_complete_ but in the dev branch for now)
* **--sharedir=**_dir_ option to override compiled default
* fix ASCII export to actually support `ascii_margin` variable

**2.0 - 3.0**:
* autoconf
* code cleanup
* replace XML code with xmllib
* use OPML as the default file format, maintaining hnb as a legacy format
* use XSLT as basis for all export activity

**3.0 and beyond**: (this is pie in the sky stuff)
* Add Qt for optional GUI, maintaining console mode
* (???) Complete rewrite, maybe as an interpreted language (for example, Perl/TK or Python/Qt)
