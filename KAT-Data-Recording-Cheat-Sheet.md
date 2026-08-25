# KAT data recording cheat sheet

[← K4 Wiki Home](https://github.com/boredowl-public/K4/wiki) | [J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

This tutorial shows how a J4 dashboard creates experiment runs, records structured samples, and exports a run from KAT as CSV. The worked example is adapted from `TurbineDAQ.katmd`.

## The short version

1. Choose a system ID and generate a new integer run number.
2. Call `experiment` once to create the run.
3. If it succeeds, call `ed-settings` with the same system ID and run.
4. Create a reusable Record with `createRecord`.
5. For every sample, fill its fields with `record`, optionally `stamp` it, and call `ed-insert`.
6. Stop recording by making your program stop calling `ed-insert`.
7. In KAT, choose **File → Export Data...**, select the run, and save the CSV file.

## Database structure

KAT records to the SQLite database `~/katdata.db` by default. It creates three tables.

### Experiment: one row per run

| Column | Meaning |
| --- | --- |
| `systemid` | System or instrument identifier. |
| `run` | Integer run number. |
| `description` | Human-readable description of the run. |

The pair `(systemid, run)` is unique. Two systems may therefore both have run 1, but one system cannot create run 1 twice.

### ExperimentalData: sampled records belonging to a run

| Column | Meaning |
| --- | --- |
| `systemid`, `run` | Foreign key identifying the Experiment row. |
| `row` | Zero-based row number within the selected run. |
| `timestamp` | Sample time. J4 uses epoch milliseconds. |
| `source` | Short source label supplied to `ed-insert`, such as `rpm`. |
| `data` | The J4 Record serialized as JSON. |
| `xfer` | Reserved transfer timestamp; initially SQL `NULL`. |

The triple `(systemid, run, row)` is unique. `ed-settings` selects the system and run used by later inserts. Its internal row counter starts at 0 and advances for each queued insert.

Changing the run number with `ed-settings` resets the counter to 0. Calling it again with the same run preserves the counter—even if the system ID changes—so use a new run number when starting a new recording.

### Environment: timestamped context outside a run

| Column | Meaning |
| --- | --- |
| `systemid` | System identifier selected by `env-settings`. |
| `timestamp` | Time attached to the Record. |
| `data` | The Record serialized as JSON. |
| `xfer` | Reserved transfer timestamp; initially SQL `NULL`. |

Environment rows are not tied to an experiment run. They are useful for calibration, configuration, weather, or other context that changes independently of sampled run data.

~~~forth
." room,temp,pressure" createRecord constant room-env
." turbine-1" env-settings

." room" ." lab" room-env record
." temp" 22.4 room-env record
." pressure" 101.2 room-env record
room-env stamp env-record
~~~

## Recording words

| Word | Stack effect | Purpose |
| --- | --- | --- |
| `persistself` | `( -- )` | Restore and register a compiled word's persistent self value. Useful for run counters. |
| `@self` / `!self` | `( -- value )` / `( value -- )` | Fetch or store the enclosing compiled word's self value. Compile-only. |
| `persists` | `( -- )` | Save registered persistent values immediately. |
| `experiment` | `( systemid run description -- success )` | Create the Experiment row and return a Boolean result. |
| `ed-settings` | `( systemid run -- )` | Select the run used by later `ed-insert` calls. |
| `ed-row` | `( -- row )` | Push the next zero-based ExperimentalData row number. |
| `createRecord` | `( keys -- record )` | Create a mutable Record from comma-separated field names. |
| `record` | `( key value record -- )` | Set one existing Record field. Values may be numbers, Booleans, or Strings. |
| `stamp` | `( record -- record )` | Set the Record timestamp to the current epoch time in milliseconds. |
| `ed-insert` | `( source record -- )` | Queue the Record for insertion into the selected run. |
| `env-settings` | `( systemid -- )` | Select the system used by later `env-record` calls. |
| `env-record` | `( record -- )` | Insert a Record into Environment. |
| `databaseexception` | `( -- string )` | Push the most recent database error, or an empty String. |

`ed-insert` and `env-record` automatically stamp an unstamped Record. Calling `stamp` explicitly is useful when the timestamp should represent sample acquisition rather than the slightly later insertion call.

## Generating run numbers

This pattern from `TurbineDAQ.katmd` stores the run counter under the compiled word's name. Passing true increments and saves it; passing false only reads it. A fresh counter defaults to 0, so the first incremented run is 1.

~~~forth
: runnumber
    persistself
    if
        @self 1 + !self
        persists
    then
    @self
;

false runnumber .   (* inspect the current run *)
true runnumber .    (* allocate and save the next run *)
~~~

## Starting and stopping a recording

There is no built-in `start-recording` or `stop-recording` state. `experiment` creates metadata, and `ed-settings` selects where rows go; neither word starts a background recorder. Your handler decides whether to call `ed-insert`.

The turbine dashboard uses a Boolean variable as that gate:

~~~forth
." turbine-1" constant sysid

variable isrecording
false isrecording !

: start-recording
    sysid true runnumber       (* systemid run *)
    dup >r                     (* preserve run for ed-settings *)
    ." RPM recording" experiment
    if
        sysid r> ed-settings
        true
    else
        r> drop
        false
    then
;

: StartButton
    start-recording isrecording !
;

: StopButton
    false isrecording !
;
~~~

Here recording stops when `StopButton` stores false. Incoming signals may continue, but the sample handler no longer calls `ed-insert`. Selecting another run changes the destination; recreating the J4 interpreter clears the current `ed-settings`; exiting KAT waits for already queued ExperimentalData writes to finish.

## Complete turbine-style sample recorder

This is the recording core extracted and simplified from `TurbineDAQ.katmd`. The same mutable Record is reused for every sample; `ed-insert` serializes its current values for each row.

~~~forth
." turbine-1" constant sysid

: runnumber
    persistself
    if @self 1 + !self persists then
    @self
;

." hz,rpm" createRecord constant rpm-record
." rpm" constant rpm-source

variable isrecording
false isrecording !

: start-recording
    sysid true runnumber
    dup >r
    ." RPM recording" experiment
    if
        sysid r> ed-settings
        true
    else
        r> drop
        false
    then
;

: StartButton start-recording isrecording ! ;
: StopButton false isrecording ! ;

(* Stack: hz rpm -- *)
: record-rpm
    ." rpm" swap rpm-record record
    ." hz"  swap rpm-record record
    isrecording @ if
        rpm-source rpm-record stamp ed-insert
        ed-row .
    then
;

(* Example samples *)
StartButton
50 300 record-rpm
51 306 record-rpm
StopButton
~~~

Create the Experiment row before calling `ed-settings`; otherwise the ExperimentalData foreign key cannot be satisfied. If `experiment` returns false, inspect `databaseexception` and do not enable recording.

ExperimentalData writes are queued on a background writer. `databaseexception` can therefore be updated after `ed-insert` returns; an immediate read is not a guaranteed acknowledgement of that queued row.

## Exporting a run from KAT

1. Choose **File → Export Data...**.
2. Select a run. KAT displays `system / run — description (row count)` and orders systems alphabetically with newest run numbers first.
3. Choose **Export...**.
4. Select the destination. The suggested filename is `<systemid>-run-<run>.csv`; unsafe filename characters in the system ID are replaced with `-`.

KAT waits for already queued ExperimentalData writes before listing or exporting runs. The menu exports one ExperimentalData run at a time. It does not currently export the Environment table.

## CSV format

The first three columns are always:

~~~text
run,row,timestamp
~~~

They are followed by the Record fields in their original `createRecord` declaration order. Field-name headers are quoted. For the turbine Record, the file resembles:

~~~csv
run,row,timestamp,"hz","rpm"
1,0,1787702400123,50.0,300.0
1,1,1787702400187,51.0,306.0
~~~

Important details:

- `timestamp` is epoch milliseconds, not a formatted date.
- Numeric values are exported as numbers, Booleans as `true` or `false`, and Strings as quoted CSV with embedded quotes doubled.
- An unassigned Record field is an empty CSV cell.
- `systemid`, experiment description, and `source` identify the selected data in the database but are not CSV columns.
- Every row in a run must use exactly the same Record field names in the same order. Export stops with `Run contains incompatible Record layouts` if layouts differ.
- A run with no samples exports only `run,row,timestamp`.

## Practical checklist

- Use a stable, short system ID.
- Allocate a new integer run and check the Boolean returned by `experiment`.
- Call `ed-settings` only after the Experiment row exists.
- Declare one Record layout per exported run and keep its field order stable.
- Stamp at acquisition time when timing matters.
- Put the `ed-insert` call behind an explicit Boolean recording gate.
- Stop by closing that gate; do not rely on `ed-settings` to stop insertion.
- Allow for asynchronous database errors and inspect `databaseexception` during monitoring.
- Use **File → Export Data...** for ExperimentalData; export Environment separately if required.
