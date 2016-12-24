# Known Bugs

* `ascii_margin` is not recognized on export (ASCII)
* `status -c|--clear` drops any message that should be displayed
* Tines does not preserve any values in the OPML `<head>` element.
* Menu handling is not robust. Tines needs to throw an error when the user (or RC file) tries to define too many entries in a menu.
