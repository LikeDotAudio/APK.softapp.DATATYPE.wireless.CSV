# Operator manual: DATATYPE.wireless.CSV

## Purpose

The worker reads a wireless coordination CSV export. It sorts the export into one of three layouts. It returns one record for each row that carries a usable frequency.

The worker has no screen of its own. It takes jobs from the message bus and answers on the message bus. The panel that shows the table is in the Data Migration tab of APK.audio.

![Output of read-only commands in this repository](../📸Shots/DATATYPE.wireless.CSV-output.png)

Figure 1. Real output of read-only commands run in this repository: the configuration, the files and the header line of a fixture.

## Before you start

- You need a wireless coordination CSV export.
- The file must be 8 MiB or smaller.
- The broker and the worker containers must run.
- Check the first line of the file. It names the columns.

## Start the worker

1. Set the variable `APK_DEPS_TOKEN` for the image build.
2. Run `docker compose -f PODS/POD.workers/Docker/docker-compose.yml up -d --build wireless-csv` from the APK.audio root.
3. Check that the container `Worker-WIRELESS_CSV` is healthy.

The worker opens no network port. Its only door is the bus.

## Import a file in the panel

1. Open the Data Migration tab.
2. Open the frame for this format.
3. Press the button **LOOK FOR CSV FILE (.csv)...**.
4. Select the file.
5. Wait for the table to fill.

The browser reads the file and sends its content as a job. The panel sends no file path. The table shows these columns: channel_name, zone, group, device, frequency_mhz, band.

## Layouts the worker recognizes

| Layout | The first line has | How the worker reads a row |
|---|---|---|
| Soundbase CSV Export | `SPACING` and `FREQUENCY` | By position: group, model, band, name, preset, spacing, frequency. |
| Standard Zone/Group CSV | `ZONE` and `FREQ` | By position: zone, group, device, name, frequency. |
| Arbitrary Custom CSV | Any other header | The first number between 100 and 3000 MHz in the row. The other fields stay empty. |

## Import a file from the bus

1. Subscribe to `APK.audio/System/Protocols/wireless_csv/incoming/result`.
2. Build a job with a `job_id`, a `filename` and either `text` or `content_b64`.
3. Publish the job to `APK.audio/System/Protocols/wireless_csv/outgoing/job`. Do not set the retain flag.
4. Wait for the answer with the same `job_id`.
5. Read `ok` first. When `ok` is false, read `error`.

The answer is not retained. A client that subscribes late does not get it.

## See the imported carriers

The worker keeps the carriers of each imported file until you import a file with the same name again. It also keeps them until it restarts. Each carrier appears on the bus under `APK.audio/System/Protocols/wireless_csv/Device/`. A carrier has the status `discovered`. That means that a plan names it. It does not mean that a transmitter answered.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| No answer arrives. | The worker container is not running, or the broker is down. | Start the broker and the worker. |
| The answer says the job has no job_id. | The job has no `job_id` string. | Add a `job_id`. |
| The answer says the job carries neither text nor content_b64. | The file content is missing. | Add the content. |
| The answer says the file is too large. | The file is larger than 8 MiB. | Split the file. |
| `status` is `empty`. | No row has a usable frequency. | Check the file and `skipped_rows`. |
| A second job gets a busy answer. | One job runs at a time. | Send it again later. |
| The layout name is "Arbitrary Custom CSV". | The first line has no `ZONE` and `FREQ`, and no `SPACING` and `FREQUENCY`. | Correct the first line of the file. |
| A SoundBase row has a frequency outside 100 to 3000 MHz. | The SoundBase layout does not apply the range check. | Check the frequencies yourself. |

## Limits

- Usable frequencies are above 100 MHz and below 3000 MHz.
- The worker reads columns by position in two layouts. A moved column gives a wrong field.
- The SoundBase layout does not check the frequency range. The other two layouts do.
- The custom layout keeps only the frequency.
