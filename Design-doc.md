# mindr - Design document for browser-based app

Fundamental data storage should always be *a set of text files in a directory*.

Idea is for user to sync the notes directory with DropBox.

Tags are written in each note, using "@tag:[tagname]" syntax

Collections are lists of note-names, stored as text files in a separate directory.

App allows tag-centric modifications, such as delete and rename.

## Appearance

Similar layout to nv

Additional panes for tags and collections.

Button toggles between edit and view modes. Therefore, no need to have view auto-update while editing.

## Nice-to-have features

Group-tagging, e.g. cmd-click on multiple notes and assign to a tag or collection.

Wiki-style links.

In-note table of contents.

## Architecture

Probably all javascript, i.e. no need for a Python backend.

## Other notes

Chrome seems to be able to open any website as a stand-alone-app - basically the same as a browser window, but without tabs, URL bar, etc.
http://www.addictivetips.com/web/open-a-website-as-a-stand-alone-app-in-chrome/