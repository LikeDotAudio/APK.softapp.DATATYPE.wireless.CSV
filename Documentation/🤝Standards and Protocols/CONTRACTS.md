# Contracts: DATATYPE.wireless.CSV

Each line gives the code that keeps the contract. Paths are relative to this repository.

## MQTT topics

| Topic | Direction | Retained | Payload | Kept by |
|---|---|---|---|---|
| `APK.audio/System/Protocols/wireless_csv/outgoing/job` | subscribe | no | `{job_id, filename?, text? \| content_b64?}` | `SRC/src/lib.rs:6` |
| `APK.audio/System/Protocols/wireless_csv/incoming/result` | publish | no | `{schema:1, job_id, tool, ok, result, error, elapsed_ms}` | `SRC/src/lib.rs:7` |
| `APK.audio/System/Protocols/wireless_csv/incoming/api` | publish | yes | the worker's self description, written by `apk-plugin-runner` | `SRC/src/lib.rs:98` |
| `APK.audio/System/Protocols/wireless_csv/Device/{key}/{leaf}` | publish | no | one topic per leaf, restated every `restate_s` | `SRC/src/carriers.rs:7` |
| `APK.audio/Discovery/wireless_csv/{deviceId}` | publish | per runner | DiscoveryPresence, status `discovered` | `SRC/src/carriers.rs:8` |

The `text` field wins over `content_b64`. A job over `max_job_bytes`, or without a `job_id`, is answered with `ok: false`. The job reader is `read_file_job` in the wireless kernel (DATATYPE.wireless.CSV, `SRC/kernel/src/job.rs`). `tool` is `DATATYPE.wireless.CSV` (`SRC/src/lib.rs:34`).

## Result document

`result` is `{status, source_file, pattern, pattern_name, total_records, skipped_rows, records[]}`. Each entry is `{zone, group, device, channel_name, frequency_mhz, band}`. The shape is pinned by the test `the_result_shape_is_pinned` (`SRC/src/lib.rs:158`).

## Carrier leaves and identity

Leaves: `name`, `device_class` (`Wireless Transmitter`), `frequency_mhz`, `channel`, `band`, `model`, `manufacturer`, `device`, `zone`, `group`, `source_file` (`SRC/src/carriers.rs:51`). A value the file does not carry is `-`. An empty `band` takes the ITU band of the frequency (`SRC/src/carriers.rs:141`).

`deviceId` is `wireless_csv:plan:{fnv1a64(unit)}` (`SRC/src/carriers.rs:23`). The unit for this format is: file, zone, group, device, channel name (`SRC/src/lib.rs:61`). An address is never an identity.

## Configuration, `SRC/config.ini` section `[wireless_csv]`

| Key | Value shipped | Read by |
|---|---|---|
| `raise`, `enabled` | `compose`, `true` | `apk-plugin-runner` |
| `max_job_bytes` | 8388608 | `SRC/src/lib.rs:43` |
| `restate_s` | 30 | `SRC/src/carriers.rs:224` |
| `presence_protocols`, `presence_inactive_after_s` | `wireless_csv`, 90 | runner presence tracker |

The file is compiled into the binary (`SRC/src/lib.rs:37`).

## Environment variables

| Variable | Default | Meaning | Kept by |
|---|---|---|---|
| `MQTT_HOST`, `MQTT_PORT` | `broker`, `1883` (from `APK_WORKER_MQTT_HOST`/`PORT`) | broker address | `Docker/docker-compose.yml:45` |
| `APK_MQTT_USERNAME`, `APK_MQTT_PASSWORD` | empty | broker sign-in | `Docker/docker-compose.yml:47` |
| `APK_NODE`, `APK_IMAGE_REV`, `APK_POD` | empty, `unstamped`, `POD.workers` | reported in `incoming/api` | `Docker/docker-compose.yml:54` |
| `APK_TELEMETRY_PORT` | 8224 | telemetry port; 0 turns it off | `SRC/agent.toml:20` |

## HTTP and container

| Item | Value | Kept by |
|---|---|---|
| `GET /status`, `GET /telemetry` | 127.0.0.1:8224 inside the container; not published | `SRC/agent.toml:21` |
| Health check | `apk-plugin-health` | `Docker/docker-compose.yml:59` |
| Container | `Worker-WIRELESS_CSV`, project `workers`, read-only root, all capabilities dropped | `Docker/docker-compose.yml:27` |

## Input layouts

| Layout | Selected by | Kept by |
|---|---|---|
| `SoundbaseReport` | header has `SPACING` and `FREQUENCY`; columns by position, frequency is column 7; no range check | `SRC/importer/src/lib.rs:92` |
| `StandardZoneGroup` | header has `ZONE` and `FREQ`; first five cells; 100-3000 MHz exclusive | `SRC/importer/src/lib.rs:109` |
| `UnknownCustom` | any other header; first in-range number of a row | `SRC/importer/src/lib.rs:140` |

## Library contracts

| Item | What it is | Where |
|---|---|---|
| `RecognizedCsvPattern`, `StandardRfRecord`, `CsvRecognizedResult` | the parser types | `SRC/importer/src/lib.rs:15` |
| `apkaudio-wireless-kernel` | `USABLE_MHZ`, `is_usable_mhz`, `import_status`, the job envelope; the four sibling importers use it | `SRC/kernel/src/lib.rs:14` |
| `apk_wireless_import` | Python package: `MARKER_HEADERS` = ZONE, GROUP, DEVICE, NAME, FREQ_MHZ, PEAK; status words `live`, `stub`, `unavailable` | `SRC/python/apk_wireless_import/__init__.py:28` |
| `IMPORT.file.CSV/Entry.py` | `convert_unknown_csv_report(path)` over `oaRustCore.csv_parser`; `report_status()` | `IMPORT.file.CSV/Entry.py:30` |

## Outside standards and shared contracts

- MQTT, through the shared runner `apk-plugin-runner` and `apkaudio-contracts`, tag `sdk-v2.5` (`SRC/Cargo.toml:37`).
- MHz frequencies; ITU band names VHF and UHF for the carrier `band` leaf.

## Self-test, build and dependency contracts

| Item | Contract | Kept by |
|---|---|---|
| `APK.audio/System/Protocols/wireless_csv/outgoing/selftest_run` | the runner answers it with the report of `self_test(depth)`. Checks, all of depth `Own`: `landing_spots_build`, `config_section_still_names_this_module`, `a_job_round_trips_through_the_parser` (a zone/group CSV; expects `ok` and 4 records) | `SRC/src/self_test.rs` |
| Job packet limit | MQTT maximum packet = `max_job_bytes / 3 * 4 + 64 KiB` | `SRC/src/lib.rs`, `run_job_agent` |
| Health check timing | every 60 s (start 5 s, start period 20 s), timeout 5 s, 3 retries | `Docker/docker-compose.yml` |
| Networks | `default` = `workers`; `bus` = external `apk-audio_default` | `Docker/docker-compose.yml` |
| Image | `worker-wireless-csv:local`; user `worker`, uid 10001 | `Docker/Dockerfile` |
| Python package `apk-wireless-import` 2.0.0 | Python 3.9 or later; installed from subdirectory `SRC/python` of this repository at a git rev | `SRC/python/pyproject.toml` |
| Cargo feature `worker` of `apkaudio-wireless-kernel` | adds the `job` module; parsers build without it | `SRC/kernel/Cargo.toml:25` |
| `IMPORT.file.CSV` result | `(headers, rows)` from `oaRustCore.csv_parser.convert_csv_unknown`; headers include `ZONE`, `NAME`, `FREQ_MHZ`; a missing file or a row with a wrong field count raises `OSError` (tests) | `IMPORT.file.CSV/Tests/test_negative_paths.py`, `test_rust_csv_parser.py` |
| `CSVParser.convert_csv_unknown(file_path)` | class wrapper; imports `oaRustCore` without a guard | `IMPORT.file.CSV/Methods/csv_parser.py:27` |

## Names in the source that are not contracts

The source holds these names. Each one is not a contract, for the reason given.

| Name | File and line | Why |
|---|---|---|
| `APK.audio/System/Protocols/wireless_test/Device/wireless_test_plan_` | `SRC/src/carriers.rs:257` | test value in unit test code: instance of pattern `APK.audio/System/Protocols/<token>/Device/{key}/{leaf}` |
| `APK.audio/System/Protocols/wireless_csv/Device/wireless_csv_plan_` | `SRC/src/lib.rs:238` | test value in unit test code: instance of pattern `APK.audio/System/Protocols/<token>/Device/{key}/{leaf}` |

## Audit coverage

Audit of 2026-12-24.

Read: `SRC/src/lib.rs` (code), `SRC/src/carriers.rs` (read once; the file is byte-identical in the five wireless repositories), `SRC/src/bin/apk-plugin-health.rs` (identical), `SRC/src/bin/apk-worker-*.rs`, `SRC/agent.toml`, `SRC/config.ini`, `SRC/check.sh`, `display.json`, `Docker/docker-compose.yml`, `Docker/Dockerfile`, `SRC/Cargo.toml`, `SRC/importer/src/lib.rs`, `SRC/kernel/src/*.rs`, `SRC/src/self_test.rs`, the three other `Cargo.toml` files and `pyproject.toml`, `SRC/python/**`, `SRC/importer/tests/fixtures.rs`, `IMPORT.file.CSV/` (`Entry.py`, `Methods/`, `FileReaders/from_csv_unknown.py`, `__init__.py`, `Tests/*.py`), `.gitignore`, `README.md`, the first 3 lines of each CSV fixture.

Not read: `SRC/Cargo.lock`, the rest of the CSV fixtures (bulk data), the empty `__init__.py` files.
