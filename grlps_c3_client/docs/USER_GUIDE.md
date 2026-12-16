# GRLPS C3 Python Client — User Guide

Every method, what it takes, and what it returns.

The README covers installing and the first run. This guide is the reference you come back to.

**This guide is for 1.1.3 (beta).** 1.0.0 is the stable release; its guide ships inside the 1.0.0
package. The README's "Versions" section says which to use and what 1.1.3 changes.

---

## Contents

**[Getting started](#getting-started)**

- [Runtime requirements](#runtime-requirements)
- [The two ways of working](#the-two-ways-of-working)
- [The workspace](#the-workspace)
- [Upgrading a workspace](#upgrading-a-workspace)
- [Configuration](#configuration)
- [Where the application runs](#where-the-application-runs)
- [API mode](#api-mode)

**[The API](#the-api)**

- [Call order](#call-order)
- [`GRLApiClient(config_file_path, app, ip_address, app_host, open_and_close_app)`](#grlapiclientconfig_file_path-app-ip_address-app_host-open_and_close_app)
- [`with GRLApiClient(...) as client`](#with-grlapiclient-as-client)
- [`launch_app()`](#launch_app)
- [`connect(ip_address=None)`](#connectip_addressnone)
- [`run_compliance(project_name, esdf, test_cases)`](#run_complianceproject_name-esdf-test_cases)
- [`run_exerciser(sequence_file, dry_run, hold)`](#run_exercisersequence_file-dry_run-hold)
- [`disconnect()`](#disconnect)
- [`get_telemetry()`](#get_telemetry)
- [`call_api(api_name, ...)`](#call_apiapi_name-)

**[Reference](#reference)**

- [The shipped scripts](#the-shipped-scripts)
- [What a run writes](#what-a-run-writes)
- [Troubleshooting](#troubleshooting)

---

## Getting started

### Runtime requirements

| | |
|---|---|
| OS | Windows; or macOS, with the application open on a Windows PC — see [Where the application runs](#where-the-application-runs) |
| Python | 3.11 or newer, enforced at import |
| Software | the GRLPS C3 application, installed and licensed |
| | MPP-TPR and MPP-TPT WebSocket builds: a build with API mode, whose window shows a "UI mode / API mode" choice at the top right — see [API mode](#api-mode) |
| Hardware | a GRLPS C3 tester the application can reach |

One install drives four applications:

| Application | Emulates | Typical port |
|---|---|:--:|
| `GRL-C3-MP-TPR` | a receiver, to test a transmitter | 2002 |
| `GRL-C3-TPT-MPP` | a transmitter, to test a receiver | 2004 |
| `GRL-WP-TPR-C3` | a receiver, to test a transmitter | 3003 |
| `GRL-C3-TPT-BPP-EPP` | a transmitter, in BPP/EPP firmware | 2004 |

REST and WebSocket builds are detected automatically. There is nothing to configure, and no
separate install for either.

---

### The two ways of working

**Configuration-based.** Put everything in `grl_config.json` and call each step with no arguments.
This is what the commands do.

**Script-based.** Pass what you want in the script. Anything you pass is used for that run;
anything you leave out falls back to the configuration file. Nothing is written back, so a script
that supplies its own values never disturbs the configured ones.

| Input | In the script | Falls back to |
|---|---|---|
| Application | `GRLApiClient(app=...)` | `Selected_app` |
| Tester address | `GRLApiClient(ip_address=...)` or `connect(ip)` | that application's `ip_address` |
| Project name | `run_compliance(project_name=...)` | `ProjectConfigurationModel` |
| Description file | `run_compliance(esdf=...)` | `files.EsdfConfigurationModel` |
| Test cases | `run_compliance(test_cases=[...])`, or `["ALL"]` | `Manual_test_cases.json` |
| Exerciser sequence | `run_exerciser(sequence_file=...)` | `files.ExerciserSequenceModel` |
| Dry run | `run_exerciser(dry_run=...)` | `common.exerciser.dry_run` |
| Session length | `run_exerciser(hold=...)`, or `c3-exerciser --hold SECONDS` | until Enter is pressed |

Test cases follow one rule wherever they come from: names run the ones the description file allows,
`["ALL"]` runs every case it allows, and an empty or unreadable selection runs nothing.

| `Manual_test_cases.json` holds | What happens |
|---|---|
| case names | the ones the description file allows run; any it does not allow are named and skipped |
| `["ALL"]` | every case the description file allows runs |
| `[]`, nothing, or no file | nothing runs, and the message says which file to edit |
| invalid JSON, or not a list | nothing runs, and the message says what is wrong |
| `"ALL"` together with names | nothing runs — `"ALL"` must be the only entry |

---

### The workspace

Everything lives in the directory where you ran `c3-init`:

```
your-bench-folder\
├── grl_config.json                      applications, addresses, file choices, run settings
├── JSON_User_input\
│   └── <application>\                   one folder per application
│       ├── esdf\                        put your description files here
│       ├── exerciser\                   one exerciser sequence per power profile
│       ├── project_config.json
│       ├── tester_config.json
│       ├── report_config.json
│       └── OptimumCoilValue*            optimum coil values
├── Test_Case_List_From_System\
│   └── <application>\
│       ├── Received_test_cases.json     generated: every applicable case
│       ├── Manual_test_cases.json       yours: which of them to run, or ["ALL"]
│       └── selected_test_cases.json     generated: what was actually selected
├── Run_time_files\<application>\        generated: what the application reported back
├── Runtime_Capture\<application>\       generated: the application's own reports, per run
└── logs\                                generated: one log and one HTTP trace per run
```

One workspace holds all four applications side by side. A second workspace is only needed when you
want a second set of settings.

To run the commands from somewhere else, point them at the folder:

```powershell
set GRL_C3_PROJECT_ROOT=C:\benches\my-bench
```

| Variable | Effect |
|---|---|
| `GRL_C3_PROJECT_ROOT` | use this folder as the workspace, wherever you run from |
| `GRL_C3_HOME` | where `c3-init` creates the workspace, instead of the current directory |

Importing the library never creates files — only `c3-init` writes anything.

---

### Upgrading a workspace

`c3-init` never overwrites what you have set, so run it again after upgrading the package: that is
how settings a new version adds reach a workspace that already exists.

| Run | Does |
|---|---|
| `c3-init` in an empty folder | creates the workspace and seeds it |
| `c3-init` in an existing one | merges in settings new to this version, restores missing files, reports both, and changes nothing you have set |
| `c3-init` in a workspace from an earlier version | also moves exerciser sequences that sit loose beside the configuration files into `exerciser\`, and updates a setting that names a moved file, after backing the configuration up |
| `c3-init --tester ADDRESS` | writes the tester address for `Selected_app`, or for `--app NAME`; nothing else changes |
| `c3-init --force` | replaces the configuration and the shipped example inputs with this version's defaults, after copying your configuration to `grl_config.json.bak-<timestamp>` |

The merge adds keys at any depth — a new run control inside `common.exerciser`, a whole new
application under `applications`. A key that is already there is left alone whatever its value, and
a list you have edited is left whole rather than merged entry by entry, because a list is a value
and not structure.

Files you added yourself — your description files, your exported sequences — are never touched, not
even by `--force`, which only replaces the files the package ships.

### Configuration

`grl_config.json` has three parts.

**`Selected_app`** — which application the commands drive when `--app` is not given.

**`applications`** — one block per application:

| Key | Meaning |
|---|---|
| `app_name` | must match the block's own name |
| `app_path` | the installed executable |
| `known_port` | the port the application serves on |
| `ip_address` | your tester. Ships as `192.0.2.50`, an unroutable placeholder; `c3-init --tester` sets it |
| `is_multiple_esdf_files` | run once per description file in the `esdf` folder |
| `files.EsdfConfigurationModel` | the description file, relative to this application's folder |
| `files.ExerciserSequenceModel` | the exerciser sequence, e.g. `exerciser/ExerciserSequence-MPP25.json`. A bare file name is also looked for in `exerciser\` |
| `files.OptimumCoilValue` | optimum coil values, a JSON or XML file. `OptimumCoilValueXml` is the older name for the same setting and is still read |
| `files.ProjectConfigurationModel` / `TesterConfigurationModel` / `ReportConfigurationModel` | the three setup files |

**`common`** — how a run behaves:

| Key | Meaning |
|---|---|
| `open_and_close_app` | `true` (default): open the application on this PC if it is not running, and close it at the end; an application that was already open is used, and closed at the end too. `false`: use the application that is already open, and leave it open. Can also be set per application, which wins |
| `app_host` | `"localhost"` (default), or the address of the Windows PC the application runs on — no `http://`, no port. Can also be set per application, which wins |
| `run_mode` | `compliance` or `exerciser`. The commands state their own mode and ignore this; `sample_run.main()` uses it when no mode is passed |
| `exerciser.steps` | which settings to apply, in order |
| `exerciser.verify` | `strict`, `warn` or `off` |
| `exerciser.dry_run` | compose every request and send none |
| `exerciser.stop_on_error` | stop the session at the first failed step |
| `exerciser.channels` | which live measurements to record |
| `trace_http` | write an HTTP trace beside the log |

---

### Where the application runs

Two settings say where the application is and who opens it. Put them under `common`, or under
`applications.<application>`, which wins. A script can pass them to `GRLApiClient`, which wins
over both.

| `open_and_close_app` | `app_host` | The client |
|---|---|---|
| `true` (default) | `"localhost"` (default) | opens the application on this PC if it is not running, and closes it at the end — as in 1.0.0 |
| `false` | `"localhost"` | uses the application already open on this PC, and leaves it open |
| `false` | another PC's address, e.g. `"192.0.2.20"` | uses the application already open on that PC, on its `known_port`, and leaves it open |
| `true` | another PC's address | refused before anything starts: the client can open and close the application only on the PC it is installed on |

On macOS, `open_and_close_app` must be `false` and `app_host` the bench PC's address.

The tester address (`ip_address`) is always the address **the application** uses to reach the
tester, wherever the client runs.

Every command prints which of these applies before it starts:

```
  Application          already open on 192.0.2.20, port 2004 - left open at the end
```

When the application cannot be reached, nothing starts, and the message says which address was
tried, why it failed and what to check.

---

### API mode

On MPP-TPR and MPP-TPT WebSocket builds, the client takes control of the application over its
WebSocket and answers every pop-up there. Nothing is configured: `launch_app()` switches the
application to API mode, and `disconnect()` gives control back to the window (UI mode).

| In the application's window | Means |
|---|---|
| **API mode** and a red **!** icon at the top right | the client is in control |
| pop-ups that show and close by themselves | the client answered them |
| **UI mode** selected by someone at the bench | control is taken back: the running test stops, `run_compliance()` returns `["Test Execution STOPPED: control was taken back at the bench ..."]`, and the application is left open |

API mode is refused, and nothing starts, when:

| Situation | `launch_error` begins |
|---|---|
| the build has no API mode | `This application build has no API mode` |
| another Python client is in control | `Another Python client is already controlling the application` |
| a test or exerciser session was started from the window | `The application is busy` |

REST builds answer their pop-ups over REST, as in 1.0.0, and need no API mode.

---

## The API

### Call order

```
GRLApiClient(...)        build the client
  launch_app()           start the application and pick the transport
  connect()              connect the tester; reads the licence
  run_compliance(...)    compliance: project, description file, cases, run, report
    or
  run_exerciser(...)     exerciser: apply the exported settings, start, hold, stop, capture
  disconnect()           always, in a finally
```

`launch_app()` must come first: until the application is up, nothing knows which port to talk to or
whether this is a REST or a WebSocket build. `connect()` must come before either run method — the
exerciser licence is read from the connection.

`with GRLApiClient(...) as client:` does the first two steps on entry and the last on exit, so the
block only holds the run itself.

---

### `GRLApiClient(config_file_path, app, ip_address, app_host, open_and_close_app)`

Builds the client. Starts nothing.

| Parameter | Default | Meaning |
|---|---|---|
| `config_file_path` | `"grl_config.json"` | the configuration file. Relative paths resolve against the current directory |
| `app` | `None` | which application to drive. `None` uses `Selected_app` |
| `ip_address` | `None` | the tester. `None` uses that application's configured address |
| `app_host` | `None` | the PC the application runs on: `"localhost"` or another PC's address. `None` uses the configured `app_host` |
| `open_and_close_app` | `None` | `True` opens and closes the application on this PC; `False` uses the one already open and leaves it open. `None` uses the configured value — see [Where the application runs](#where-the-application-runs) |

```python
from grlps_c3_client import GRLApiClient

client = GRLApiClient()                                   # config file, Selected_app
client = GRLApiClient(app="GRL-WP-TPR-C3")                # a named application
client = GRLApiClient(app="GRL-C3-MP-TPR", ip_address="192.0.2.77")   # one script, two benches
client = GRLApiClient(app="GRL-C3-TPT-MPP",               # the application already open
                      app_host="192.0.2.20",              # on the bench PC, from a Mac
                      open_and_close_app=False)
```

**Raises** `FileNotFoundError` if the configuration file is not there, naming the path it looked at
and the directory it looked from — the usual cause is a relative path and the wrong working
directory. **Raises** `ValueError` for an unknown `app`, listing the configured ones.

---

### `with GRLApiClient(...) as client`

Starts the application and connects the tester on entry; disconnects and closes the application on
exit — normally or through an exception. With `open_and_close_app` false, entry uses the
application already open and exit leaves it open.

```python
with GRLApiClient(app="GRL-C3-MP-TPR", ip_address="192.0.2.77") as client:
    print(client.run_compliance(test_cases=["ALL"]))
```

**Raises** `RuntimeError` on entry if the application does not start or the tester does not
connect, saying which and why. Everything is closed again first, and the block does not run.

---

### `launch_app()`

Starts the application if it is not already running, waits for its port, reads its software version
and decides the transport. With `open_and_close_app` false it starts nothing: it reaches the
application already open at `app_host`.

**Input:** none. Uses `app_path`, `known_port`, `open_and_close_app` and `app_host`.

**Returns** `True` when the application is serving, `False` otherwise. After `False`,
`client.launch_error` says why in full — which setting, what it holds and what to change.

```python
if not client.launch_app():
    raise SystemExit(client.launch_error or "could not start the application")
```

The transport is chosen here, not configured: the client asks the application whether it supports
WebSocket and uses REST when it does not. On an MPP-TPR or MPP-TPT WebSocket build this is also
where the client takes [API mode](#api-mode); when the application refuses it, `launch_app()`
returns `False` before the tester is touched.

---

### `connect(ip_address=None)`

Connects the tester and runs the version diagnostics. The exerciser licence is read from what comes
back, which is why it must happen before `run_exerciser()`.

| Parameter | Default | Meaning |
|---|---|---|
| `ip_address` | `None` | the tester. `None` uses the constructor's value, then the configured one |

**Returns** `{"success": True, "data": {...}}` once the application reports the tester connected,
or `{"success": False, "error": "..."}`:

```python
result = client.connect()
if not result["success"]:
    raise SystemExit("tester not reachable: {0}".format(result["error"]))

info = result["data"]
print(info.get("testerStatus"), info.get("firmwareVersion"))
```

The address can come from three places. The call wins, then the constructor, then the configuration
file.

---

### `run_compliance(project_name, esdf, test_cases)`

The whole compliance run: create the project, load the description file, sync the power profile to
it, select the cases, submit them, run them, and collect the report. `set_project` is the same call
under its earlier name, and takes the same arguments.

| Parameter | Default | Meaning |
|---|---|---|
| `project_name` | `None` | `None` uses `ProjectConfigurationModel` |
| `esdf` | `None` | description file relative to the application's folder, e.g. `"esdf/MyDevice.json"`. `None` uses `files.EsdfConfigurationModel` |
| `test_cases` | `None` | case names, or `["ALL"]` for every case the description file allows. `None` uses `Manual_test_cases.json`. An empty selection runs nothing |

**Returns** a one-element list describing the outcome:

| Return | Means |
|---|---|
| `["Test Execution completed"]` | every selected case reached a verdict |
| `["Test Execution INCOMPLETE: N of M selected case(s) never reached a verdict"]` | the application stopped early; the cases that never finished are named in the log |
| `["Test Execution STOPPED: control was taken back at the bench (UI mode was selected in the application window) - N of M selected case(s) never reached a verdict"]` | someone selected UI mode in the window during the run; the running test was stopped and the application left open |
| `["Test Execution STOPPED: interrupted (Ctrl+C) - the application stopped the run. ..."]` | Ctrl+C was pressed during the run; the run was stopped on the application and the report of what ran was saved. With several description files, the later ones are not run |
| `["Test Execution did not start: licence check failed - ..."]` | the tester is not licensed for the profile at the Qi version the description file asks for. Nothing was created |
| `["Test Execution did not start: ..."]` | refused before anything ran for another reason — the profile or Qi version could not be established, the application did not take them, or it cannot run that profile. The reason follows |
| `["Test Execution did not start: no project was created. ..."]` | refused before anything ran — the description file could not be verified. The reason is logged |
| `["Test Execution did not start: none of the N selected test case(s) is allowed by ..."]` | no selected name is a case the description file allows |
| `["No test cases selected for ..."]` | the selection was empty. Nothing was sent to the application |
| `["The test case selection for ... cannot be used ..."]` | the selection could not be read. Nothing was sent |
| `["esdf cannot be used for ..."]` | `is_multiple_esdf_files` is on, so a file or list passed for one run has nowhere to apply |
| `["Test Execution failed: ..."]` | the application rejected the submitted list |

**A refusal is never reported as a completion.** Only `["Test Execution completed"]` means the run
finished; `c3-run` exits `0` for that and `1` for anything else.

**Stopping a run.** Press **Ctrl+C** in the console running `c3-run` or the script. The client
sends the stop the application window's Stop button sends (`TestConfiguration/StopTestExecution`),
waits for the application to end the case, saves the report of what ran, and returns the
`STOPPED: interrupted (Ctrl+C)` line above. A second Ctrl+C after the stop has been sent leaves
without waiting for the report (`c3-run` exits `130`); the application still stops the run. A script that needs to stop a run from another
thread can send the same stop with `client.call_api(ApiName.STOP_TEST_EXECUTION)`;
`ApiName.POST_FORCE_STOP` does nothing on the TPT applications.

```python
print(client.run_compliance(
    project_name="MyProject",
    esdf="esdf/MyDevice.json",
    test_cases=[
        "8.1.1 PTX.CPX.PNG.S01.EPT.001",
        "8.1.2 PTX.CPX.PNG.S01.EPT.002",
    ],
))
```

**Case names must match what the description file makes applicable.** A name that does not is
dropped and named in the log rather than sent and silently ignored, so a typo costs one case and
not the run. An empty or unreadable selection is refused before anything is sent to the
application or the controller.

A description file supplied here is applied for this run only and put back afterwards; your
configuration file is not rewritten.

**The licence is checked for what the description file asks for:** its `PowerProfile` at its
`SpecificationSupported` Qi version. Before the project is created, that profile and version are
put on the application and read back, and the run goes ahead only when the tester reports an
active licence for them and the application reports them. Anything that cannot be established —
no licence list, no profile, no version, a setting the application does not take — refuses the
run, and nothing is created. A description file that states no version uses the application's
current one, and the log says so. Fetching the test cases goes through the same check.

With `is_multiple_esdf_files` set, the run repeats once per description file in the `esdf` folder,
each with `Manual_test_cases.json`. Passing `esdf` or `test_cases` then is refused rather than
ignored.

---

### `run_exerciser(sequence_file, dry_run, hold)`

Drives the emulator from the sequence exported by the application's own UI, instead of running
compliance cases.

| Parameter | Default | Meaning |
|---|---|---|
| `sequence_file` | `None` | the sequence to use, relative to the application's folder, e.g. `"exerciser/ExerciserSequence-MPP15.json"`. `None` uses `files.ExerciserSequenceModel` |
| `dry_run` | `None` | compose every request and send none. `None` uses `common.exerciser.dry_run` |
| `hold` | `None` | seconds the exerciser runs before the session stops by itself. `None` runs until Enter is pressed, which needs a console |

**A sequence is required, and `c3-init` seeds one per power profile** into the application's
`exerciser\` folder, so a session runs without exporting anything first. Pass one by name, or leave
`sequence_file` as `None` to use the one named in the configuration. A bare file name is looked for
in `exerciser\` too.

**The licence is checked for what the sequence asks for:** its `PowerProfile` at its
`QiSpecification` version, the same way as for a compliance run. That profile and version are put
on the application and read back before anything else is sent; on a dry run they are checked and
nothing is written. A sequence that names no profile (the C3-TPR export) uses the application's
current one, and the log says so.

To use a setup of your own, build it in the application's UI, export it, put the file in
`JSON_User_input\<application>\exerciser\` and pass or configure its name. Nothing is hand-typed
either way — what runs is what you built and saw in the application.

**Returns** a dict:

| Key | Meaning |
|---|---|
| `success` | whether the session completed |
| `error` | why it did not, when it did not |
| `dry_run` | true when nothing was sent |
| `results` | one record per step, plus `hold` and `stop` |
| `problems` | configuration problems found before anything was sent |
| `capture` | `copied_to` is the folder the evidence was copied to |
| `interrupted` | true when Ctrl+C ended it |

Each step record carries `op`, `success`, `verified` and `verify_detail`. `verified` is the part
that matters: the application returns success for a setting whether or not it took effect, so the
client reads the value back where it can.

| `verified` | Means |
|---|---|
| `changed` | the application's state moved after the write |
| `unchanged` | the application reports the same state before and after |
| `unavailable` | the application offers no read-back for this setting |
| `mismatch` | the read-back does not match what was sent |

A step for a setting the application does not have at all is marked `skipped`: the four
applications do not all have the same settings (MPP-TPR has no `save_sequence`, for example), and
that is not a failure. A setting the application has but refuses or cannot be reached for is a
failure, and with `common.exerciser.stop_on_error` true (the default) the session stops there —
running on without that setting would not be the session the sequence describes.

On MPP-TPR the cloak entry has two forms, by application build: builds with XCloak (a
**Cloak Type** choice in the exerciser's cloak settings) take Cloak Type, the entry reason and the
three XCloak values together; older builds take the entry reason alone. The client sends the form the build takes, so the same sequence runs
on both. A sequence exported with Cloak Type **XCloak** needs a build with XCloak; on an older build
that step fails and says so.

```python
outcome = client.run_exerciser(sequence_file="exerciser/ExerciserSequence-MPP15.json", hold=60)
print("capture:", (outcome.get("capture") or {}).get("copied_to"))
```

**A session has no end of its own.** With `hold` it stops after that many seconds, and that counts
as success; pressing Enter in a console ends it sooner. Without `hold` it runs until you press
Enter. Ctrl+C also stops it cleanly, and every way the emulation is stopped and the capture
collected. A session that would wait for Enter is refused before anything is sent when no console
is attached — a scheduled task, or input redirected from `NUL` — so pass `hold`, or use `dry_run`.

The `hold` record in `results` says how it ended: `reason` is, for example, `hold limit reached`,
`operator` (Enter), `interrupted` (Ctrl+C) or `link lost`, and `held_seconds` is how long it ran.

---

### `disconnect()`

Gives control back to the window (UI mode) when the client was in API mode, stops live data, closes
the HTTP session, and shuts the application down, with its window on a WebSocket build. Safe to
call more than once. **Always call it in a `finally`** — or use `with GRLApiClient(...)`, which
does — or the application is left running and the next run finds the port occupied.

The application is **left open** instead when `open_and_close_app` is false, and when control was
taken back at the bench during the session.

---

### `get_telemetry()`

The live measurements captured during a run: power, signals and packets.

**Returns** a dict, or `{}` on REST builds, which do not stream live measurements.

---

### `call_api(api_name, ...)`

Calls one application endpoint directly, for anything the methods above do not cover.

| Parameter | Meaning |
|---|---|
| `api_name` | a member of `ApiName` |
| `data` | request body |
| `params` | query parameters |
| `endpoint_params` | values substituted into the route |
| `endpoint_override` | replace the route entirely |

```python
from grlps_c3_client import GRLApiClient
from API import ApiName

client = GRLApiClient()
client.launch_app()
print(client.call_api(ApiName.GET_SOFTWARE_VERSION))
```

`client.get_available_apis()` lists the names. `check_api_health()` and `is_api_ready()` report
whether the application is answering.

---

## Reference

### The shipped scripts

The commands are not a separate implementation. They call two modules that ship inside the package,
so you can read or import exactly what they run.

| Module | Backs | Does |
|---|---|---|
| `sample_run` | `c3-run`, `c3-exerciser` | one whole session, with the step-by-step reporting |
| `get_testcases` | `c3-testcases` | the applicable case list; runs nothing |

Both take the same inputs as the methods above and return a dict:

```python
from grlps_c3_client import sample_run, get_testcases

cases = get_testcases.main(app="GRL-C3-MP-TPR")["cases"]

outcome = sample_run.main(
    app="GRL-C3-MP-TPR",
    ip_address="192.0.2.77",
    mode="compliance",
    project="MyProject",
    esdf="esdf/MyDevice.json",
    test_cases=cases[:2],
)
```

Called with no arguments, `sample_run.main()` is exactly the configuration-based run. It also takes
`sequence_file`, `dry_run` and `hold` for an exerciser session. Each module also has a `cli()`
returning 0 or 1, which is what the commands use.

Before it starts anything, `sample_run.main()` prints what the run will use — the summary `c3-run`
and `c3-exerciser` show — and stops there if something would stop the run: no tester address, a
missing description file or sequence, nothing selected, or a session that would wait for Enter with
no console attached. Every reason is printed, so one attempt shows everything there is to fix.

It returns `launched`, `connected`, `mode`, and then `compliance` or `exerciser`. A step that never
happened leaves its key out, so the absence of a key tells you where it stopped. `refused` holds the
reasons when the run was stopped before anything started.

---

### What a run writes

| Folder | Holds |
|---|---|
| `logs\` | one log per run, and an HTTP trace when `trace_http` is on |
| `Run_time_files\<app>\` | what the application reported back during the run |
| `Runtime_Capture\<app>\` | one folder per run: the application's own report folder and `run_summary.json`, plus the exerciser capture |
| `Test_Case_List_From_System\<app>\` | the applicable list, and what was selected |

Nothing is written into the installed package.

When reporting a problem, include the log and the HTTP trace for the run that failed — together
they show every call the client made and what came back.

---

### Troubleshooting

**`ACTION REQUIRED: ... ip_address is still the placeholder`**, **`No tester address is set for ...`**
The tester address has not been set: run `c3-init --tester <address>`, adding `--app <name>` for an
application other than the selected one. `192.0.2.50` is a deliberately unroutable placeholder so an
unconfigured install fails fast. A script that passes `ip_address` does not need the configured
value set.

**`No test cases selected for ...`**
`Manual_test_cases.json` for that application is empty — which is how `c3-init` creates it — or a
script passed `test_cases=[]`. Name the cases, or use `["ALL"]` for every case the description file
allows. Nothing was started.

**`The test case selection for ... cannot be used`**
The message names the file and what is wrong with it: the line and column of a JSON error, an entry
that is not a name, or `"ALL"` given together with case names. Nothing was started.

**`This session runs until you press Enter, but no console is attached to read it`**
The session was started where nobody can press Enter — a scheduled task, or input redirected from
`NUL`. Pass `hold=SECONDS` (`c3-exerciser --hold SECONDS` on the command line), run it from a
terminal, or set `common.exerciser.dry_run`.

**`RuntimeError` about the Python version at import**
The client requires CPython 3.11 or newer. Check with `python -V` (`python3 -V` on macOS).

**`The package can open and close the application only on the Windows PC it is installed on`**
`open_and_close_app` is true on macOS, or with an `app_host` that is another PC. Open the
application on the Windows PC and set `open_and_close_app` false and `app_host` to that PC's
address. Nothing was started.

**`The application window ... is open, but no application is serving port ...`**
`open_and_close_app` is true and the application's window (for example `GRL-C3-MP-TPR.exe`) is
open with no application behind it, left by an earlier run or by an application that closed
without it. Nothing was started. Close that window, or end that process in Task Manager, then run
again.

**`... cannot be reached at ...`**
`open_and_close_app` is false and nothing answers at `app_host`. The message lists what to check:
the application is open on that PC, its port, the network, and the firewall. A bench PC's address
can change after a restart — check it with `ipconfig` there.

**`This application build has no API mode ...`**, **`Another Python client is already controlling the application`**, **`The application is busy ...`**
API mode was refused, so nothing was started — see [API mode](#api-mode). Install a build with API
mode, wait for the other client or the window's test to finish, or select **UI mode** in the window
to free it, then run again.

**`Test Execution STOPPED: control was taken back at the bench`**
Someone selected **UI mode** in the application's window during the run. The test was stopped and
the application left open.

**`No GRL configuration file at: ...`**
The path is relative and resolved against the directory you are in. Run from your workspace, pass
an absolute path, or set `GRL_C3_PROJECT_ROOT`.

**`No GRLPS C3 workspace in: ...`**
`c3-init` has not been run in this folder.

**`The exerciser sequence for ... is missing`**
The message lists the sequences that are there; point `files.ExerciserSequenceModel` at one of
them. `c3-init` seeds one per power profile, so this normally means the file was moved or renamed.
For a profile that is not seeded, export the sequence from the application's own UI into
`JSON_User_input\<application>\exerciser\`.

**The application does not start**
Check `app_path` for that application, and that the C3 software runs on its own. Close any copy
already running — a client that finds the port occupied talks to the copy it did not start and
cannot shut it down.

**`Controller is wrong. Expecting powerProfile in ...`**
The tester's firmware does not support the profile in the description file. The BPP/EPP firmware
exposes only its own profiles, whatever description file is selected.

**`Licence check FAILED - the project was not created`**, **`Exerciser mode blocked`**
The tester is not licensed for what the run asks for. The message gives the profile and Qi version
asked for, the file they came from, and every licence the tester has. Use a description file or
sequence for a profile and version on that list, or have the licence added. Nothing was started.

**A case I asked for did not run**, **`Test Execution did not start: none of the ... selected test case(s) is allowed by ...`**
Names must match what the description file makes applicable. Unmatched names are named in the log.
Refresh the list with `c3-testcases` and copy them verbatim, or use `["ALL"]`.

**Zero applicable cases**
The description file does not describe the connected device, or the profile does not match. The
applicable count is per profile: `c3-testcases` prints it.

**A session that will not stop**
An exerciser session without `hold` runs until Enter. If no console is attached it is refused before
anything is sent, so nothing was started. From a script, pass `hold=SECONDS`; from the command
line, `c3-exerciser --hold SECONDS`.
