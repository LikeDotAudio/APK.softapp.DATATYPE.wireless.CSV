# Character: DATATYPE.wireless.CSV

The code is small and careful. It would rather say nothing than say something the file did not say.

## It asks the header, then stops guessing
The classifier has three answers and names the answer it chose. `pattern_name` says "Arbitrary Custom CSV" when it knows only a frequency (`SRC/importer/src/lib.rs:80`).

In that layout the code leaves the rest blank. "Only the frequency was found; the rest is unknown, and left empty rather than labelled" (`SRC/importer/src/lib.rs:148`).

## A scar: the test that overwrote live data
The parser once published what it read, retained, to the loopback broker. A test run then "overwrote the live `ImportedData`" (`SRC/importer/src/lib.rs:59`). The parser now opens no broker: "Nothing in this file opens a broker." (`SRC/importer/src/lib.rs:7`).

## It is the root of the family
This repository also holds the kernel that the four sibling importers share. Its header says why: "Four importers used to re-type `f > 100.0 && f < 3000.0`" (`SRC/kernel/src/lib.rs:7`).

## The family voice
The carrier code is the same in all five wireless workers. It says "THE SAME PATH PLUGIN.WIFI TAKES." (`SRC/src/carriers.rs:11`) A file import and a live radio scan speak one tree. It also says "Nothing here is guessed" (`SRC/src/carriers.rs:65`).
