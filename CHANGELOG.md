# Changelog

## 1.1.3 (beta)

- **Only the application a run used is closed.** With `open_and_close_app` true, the client closed
  whatever program was serving the application's port, even when that program never answered as
  the GRL application. A run that failed with `Failed to get software version` ended an unrelated
  program on that port. A script that created the client's application controller and dropped it
  without using it closed an application somebody else had open. The client now closes only the
  application it opened, or one that answered it during the run. Anything else is left running,
  and the log says so.

## 1.1.2 (beta)

- **Closing the application closes its window too.** With `open_and_close_app` true on an MPP-TPR
  or MPP-TPT WebSocket build, the client closed the application but its window
  (`GRL-C3-MP-TPR.exe`, `GRL-C3-MP-TPT.exe`) stayed open with nothing behind it. The application
  opens its window as its own process, and the client ended only the application's process. The
  client now ends the application together with the window it opened. A window you opened
  yourself is never closed.
- **A window left open with nothing behind it is reported, not launched into.** Opening the
  application while such a window was open gave a second window (MPP-TPT), or the new application
  shut down while it started and the run failed with only `Failed to launch GRL application`
  (MPP-TPR). The client now starts nothing and says which window to close.

## 1.1.1 (beta)

- **Ctrl+C stops a compliance run on the application.** `c3-run` and `run_compliance()` now send
  the stop the application window's Stop button sends, wait for the application to end the case,
  save the report of what ran, and end with `Test Execution STOPPED: interrupted (Ctrl+C)`. With
  several description files, the later ones are not run. A second Ctrl+C after the stop has been
  sent leaves without waiting for the report. Before, Ctrl+C ended only the client and the run went on in the
  application.
- **The client's own stop reaches the application.** It used `ConnectionSetup/
  ForceStopCurrentExecution` as a POST; the application declares it as a GET, so the request was
  answered 404 and the run went on - including when the client stopped a run that had stopped
  producing data. The client now uses `TestConfiguration/StopTestExecution`, available as
  `ApiName.STOP_TEST_EXECUTION`, and waits for the application to leave BUSY.
  `ApiName.POST_FORCE_STOP` is sent as a GET now; it does nothing on the TPT applications.
- **`c3-exerciser --hold SECONDS`** stops the session by itself after that many seconds, as
  `run_exerciser(hold=...)` does, so a timed session runs from the command line where nobody can
  press Enter (a scheduled task, CI).

## 1.1.0 (beta)

Beta: complete and tested on MPP-TPR and MPP-TPT benches, from Windows and from macOS, but newer
than 1.0.0 and less used. Settings and messages may still change before it is marked stable.
1.0.0 stays the stable release. See "Versions" in the README.

- **API mode on MPP-TPR and MPP-TPT WebSocket builds.** The client takes control of the
  application over its WebSocket and answers every pop-up there. The window keeps showing the run,
  with **API mode** and a red **!** icon while the client is in control. This needs an application
  build with API mode. On an older WebSocket build, the client stops with that reason before it
  touches the tester. REST builds work as before.
- **Taking control back at the bench.** Selecting **UI mode** in the window stops the running
  test. The run ends with `Test Execution STOPPED: control was taken back at the bench`, and the
  client leaves the application open for the person using it.
- **New settings `open_and_close_app` and `app_host`**, under `common` or per application:
  - `true` (the default) opens the application on this PC if it is not running and closes it
    after the run, as before;
  - `false` uses the application that is already open, on this PC or on the PC named by
    `app_host`, and leaves it open.

  Every problem with these settings is reported with the setting, its value and what to change.
- **macOS.** The client runs on macOS against the application on a Windows PC
  (`open_and_close_app` false, `app_host` set to that PC).
- **Reports and exerciser captures are downloaded through the application**, from the folder the
  application names and once it has finished writing it. A run from macOS saves the same files as
  a run on the bench PC.
- **The client no longer clicks the application's window**, and `pywinauto` is no longer
  installed.
- **The licence is checked for exactly what the run asks for.** A compliance run, and fetching
  its test cases, ask for the description file's power profile at its Qi version
  (`SpecificationSupported`); an exerciser session asks for its sequence file's. The client puts
  that profile and version on the application, reads them back, and goes ahead only when the
  tester has a licence for them. Anything that cannot be established - no licence list, no
  profile, no version, a setting the application does not take - stops the run before anything
  starts.
- **MPP-TPR exerciser: the cloak entry is sent the way the application build takes it.** Builds
  with XCloak (a **Cloak Type** choice in the exerciser's cloak settings) take the cloak entry as
  one setting carrying Cloak Type, the entry reason and, for XCloak, Forced, Duration and Detect
  Ping Delay; older builds take the entry reason alone. The client sends the first and, when the
  build answers that it has no such setting, the second. The seeded sequences run unchanged on both. A sequence exported with
  Cloak Type XCloak is sent as XCloak; on an older build, which has no XCloak, that step fails
  with that reason instead of being sent as a plain Cloak.
- `c3-init` checks `app_path` only for an application the client opens itself.

## 1.0.0 (stable)

First release.

- Drives all four GRLPS C3 applications from one install: MPP-TPR, TPT in its MPP firmware,
  C3-TPR, and TPT in its BPP/EPP firmware. The application is chosen per run with `--app`
  or by `Selected_app`, without editing anything else.
- REST and WebSocket builds are detected automatically.
- Compliance runs: create the project, load a WPC signed or legacy description file, sync the
  power profile, fetch and filter the applicable cases, run them, answer operator pop-ups, and
  collect the report archive and per-case captures.
- Exerciser sessions driven by the sequence file exported from the application's own UI,
  with per-step read-back and a guaranteed stop.
- Five commands: `c3-init`, `c3-apps`, `c3-testcases`, `c3-run`, `c3-exerciser`.
- Workspace model: configuration, inputs and all output live in the directory you run in.
- Every input can come from the configuration file or from your script, with the script
  winning and the configuration as the fallback: application, tester address, project name,
  description file, test cases and exerciser sequence.
- User guide shipped inside the package, covering every method, its inputs and what it
  returns, the workspace layout and troubleshooting.
