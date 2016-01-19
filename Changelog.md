**1.9.20**:
This version sports the following updates over _hnb_:
* Updated menus
* A barge-load of documentation updates
* Bugfixes and other features merged from the _lhnb_ project (Issue #1 closed) 
* Tines now looks for `~/.tines` and `~/.tinesrc` as its default data and configuration files, respectively. You should consider merging your old data with the new files, as the new files include documentation, the updated menus, and other functionality.
* New command: `toggle_text` — sets or clears a text marker for the selected entry, mapped to **F3**. Includes string variables for configuring the desired marker. This can be used, for example, to transform text entries to paragraphs and other entries to headings.
* Behind the scenes changes to prepare for UTF-8 support.

**1.9.19**
The fork from hnb 1.9.18pre7.
This version runs on 64-bit computers and fixes a minor bug that caused other outliners to reject hnb's OPML export. 
