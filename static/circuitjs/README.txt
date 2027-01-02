CircuitJS1, a circuit simulator

Version 5.0.6ts, commit 602b43ac2c3b17ca7afcd6a2649ead84bec6054f
https://github.com/pfalstad/circuitjs1
Original by Paul Falstad. JavaScript conversion by Iain Sharp.
about.html names everyone else who worked on it.

Free software under the GNU General Public License, version 2 or, at your
option, any later version. It comes with NO WARRANTY. COPYING.txt is the
licence.

THE SOURCE of the very program in this folder, with everything that builds
it, is source.zip in this folder.

Pages of this website show the simulator in a frame, as a separate program.

CHANGED FOR PLANTOIR on 2026-12-28 (https://plantoir.app). Each changed file
says so in its first line. What was changed:

- ts/main.ts: no Dropbox
- ts/main.ts: no link to share
- ts/main.ts: nothing installed in the reader's browser, and none of the author's own tests
- ts/main.ts: none of the author's own tests
- ts/UIManager.ts: nothing asked for in the empty frame below the sliders, which showed the author's own page
- ts/CirSim.ts: no circuit fetched from an address in the page's own address
- ts/Menus.ts: no Dropbox in the File menu
- ts/Menus.ts: no link to share in the File menu
- ts/Menus.ts: a part's name from a circuit's file is shown as text, never read as HTML
- ts/EditInfo.ts: no links to the simulator's help pages, which are not carried
- ts/CommandPaletteRegistry.ts: no Dropbox in the search of commands
- ts/CommandPaletteRegistry.ts: no link to share in the search of commands
- ts/CommandManager.ts: no Dropbox, and no link to share
- ts/CommandManager.ts: no link to share
- ts/CommandManager.ts: a circuit a page locks cannot be unlocked by searching the commands
- ts/CommandManager.ts: KiCad's symbols are fetched only when they are asked for
- ts/KicadExporter.ts: KiCad's symbols are fetched only when they are asked for
- ts/KicadExporter.ts: KiCad's symbols are fetched only when they are asked for
- ts/circuitjs/about.html: the icons' own licence
- ts/circuitjs.html: replaced by index.html, which loads nothing from another
  website, and start.js, which takes the circuit from the page that shows it
- licence.html: added
- the icon font: left out, four of its icons being Flaticon's, and replaced by
  icons.css (icons-licence.txt)

Left out of the source, because this program is not made from them: the
author's tests, his pages about embedding, the helper that stays in a
browser, and the dialogs of the commands taken out.

TO BUILD IT from source.zip, with Node and esbuild installed in a folder:
  node plantoir/build-engine.mjs <ts, whole path> <out, whole path> <node_modules, whole path>
and copy ts/style.css, ts/public/*, ts/circuitjs/about.html and the files in
plantoir/ beside the two files it writes.

kicad-symbols.js: symbols from the KiCad libraries, CC-BY-SA 4.0 with an
exception for designs that use them. https://www.kicad.org/libraries/license/
canvas2svg: Copyright (c) 2014 Gliffy Inc., MIT. LZString (c) 2013 pieroxy, MIT.
