MISL website refresh — how to apply
====================================

What this is
  The same site, same layout, same red colour scheme and same content,
  with better fonts, larger/darker text, a readable menu, and a layout
  that works on phones. Nothing in the page content was changed.

Files
  files/misl-refresh.css   NEW  - all visual improvements (one file)
  files/misl-refresh.js    NEW  - makes the mobile menu (three-line button) open/close
  *.html (16 pages)        CHANGED - each page got 3 small edits:
      1. two <link> lines in <head> that load the fonts and misl-refresh.css
      2. the broken links to files/theme/plugins.js and custom.js
         (those files do not exist at that path) replaced by misl-refresh.js
      (misl-refresh.patch shows the exact line-by-line changes)

How to apply (GitHub website, no tools needed)
  1. Open https://github.com/misl-skku/misl-skku.github.io
  2. "Add file" > "Upload files"
  3. Drag in everything from this folder, keeping the "files" folder
     (GitHub replaces the existing .html files with these versions).
  4. Commit. The site updates within a minute or two.

How to undo
  Delete the line  <link rel="stylesheet" ... href="files/misl-refresh.css?v=1" />
  from a page (or revert the commit) and that page looks exactly like before.

Notes
  - Title and headings use Montserrat in place of Komika Axis. To bring back
    Komika Axis, delete the "font-family: var(--misl-display) !important;" lines
    in files/misl-refresh.css.
  - Colours, sizes and fonts are set at the top of files/misl-refresh.css
    (the :root block), so you can fine-tune them in one place.
  - After changing misl-refresh.css later, bump ?v=1 to ?v=2 in the pages
    so browsers fetch the new version.
