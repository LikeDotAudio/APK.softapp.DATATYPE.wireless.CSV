# Development ideas: DATATYPE.wireless.CSV

Directions that the code and its history show. Planned work lives in the APK.audio roadmap, not here.

## One kernel for the wireless family
The frequency rule, the status word and the job envelope live once, in `SRC/kernel` (`SRC/kernel/src/lib.rs:3`). A sibling links it by git revision. A change to the band rule therefore moves through one crate and one revision bump.

## Classify before you parse
The header picks the layout (`SRC/importer/src/lib.rs:74`). A new vendor export is a new variant of `RecognizedCsvPattern`, not a new worker. The SoundBase arm reads by position, while the SOUNDbase repository reads its header by name. The two readers of one export differ on column order and on the range check. The code shows the tension. It does not settle it.

## The Python edge keeps one vocabulary
`apk_wireless_import` holds the marker headers and status words once (`SRC/python/apk_wireless_import/__init__.py:34`). The IAS, PDF and Workbench edges pin it instead of copying it.

## A worker is a job, not a service
The worker holds no file and serves no path. A caller sends bytes and gets a document (`SRC/src/lib.rs:48`). The same parser therefore runs from a panel, a script or a test. The runner supplies session, resubscribe, busy answer and self test (ROAD-3472 is cited at `SRC/src/lib.rs:101`).

## A plan becomes presence
An imported file is turned into carriers on the same tree that radios use (ROAD-3519, `SRC/src/carriers.rs:4`). A reader that knows one radio then knows a planned one. The status stays `discovered`, so a plan never looks like a unit that answered.
