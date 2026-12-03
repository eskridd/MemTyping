# Typing in memory

A small page that shows what happens in RAM while you type. Each character becomes a byte at an address, and every edit is a burst of writes.

## What it shows

* Your text as real UTF-8 bytes in a 64 byte buffer, with the hex value and the character in each cell.
* Packets travelling from the text box to every cell that gets written.
* The fact that inserting in the middle of a sentence rewrites everything after the cursor, because the bytes have to shift.
* The other values an editor keeps up to date on each keystroke, such as length and cursor position.
* A running log and a counter of writes.

## Notes on accuracy

* The bytes are the real UTF-8 encoding of the text you type.
* The addresses are illustrative. The operating system decides where memory really lives.
* The buffer holds 64 bytes. Anything beyond that is dropped and the page tells you so.

## Browser support

Current Chromium, Firefox and Safari. The page follows your light or dark setting, can be switched manually, and skips the packet animation when reduced motion is requested.

## Dependencies

None at runtime. The IBM Plex fonts load from Google Fonts and the page falls back to system fonts if they are unavailable.
