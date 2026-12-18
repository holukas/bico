# BICO Changelog

## v2.0.4 | 18 Dec 2026

- Changed (breaking): the data blocks `QCL-ISO`, `QCL-L` and `QCL-L2` write new output column names. If your
  scripts or EddyPro metadata files use the old names, update them.
- Fixed: data block `QCL-ISO` (CH-LAE 2008) had the tag `'datablock': 'QCL-L2'`, so its column names had the tag
  `[QCL-L2]`. The column names now have the tag `[QCL-ISO]`.
- Fixed: data block `QCL-ISO` (CH-LAE 2008) used gain 1 and the unit `nmol+1 mol-1` for all variables. The new
  values are:
  - `12C16O18O`, `12C16O2` and `13C16O2`: unit `umol+1 mol-1`, gain 1000.
  - `CO2_CALIBRATED`: unit `umol+1 mol-1`, gain 10000.
  - `d13C` and `d18O`: unit `permil`, gain 10000, offset 1000.
- Fixed: data block `QCL-L2` (CH-LAE 2005) contains no QCL data. Its 16 bytes are a second copy of the LI-7500
  record. The block now uses the layout of `IRGA75-A`, and each variable name starts with `IRGA75_COPY_`. The old
  `_MAYBE_*` variables were bytes of this LI-7500 record.
- Changed: data block `QCL-L` (CH-LAE 2005): the variables `N2O_DRY`, `CO2_DRY` and `H2O_DRY` are now `N2O`
  (nmol mol-1), `CO2` (umol mol-1) and `H2O` (mmol mol-1). The system did not dry the sample air, so these values
  are not dry mole fractions.
- Docs: the notes for `QCL-ISO`, `QCL-L` and `QCL-L2` give the measurement campaigns, the meaning of the status
  values and the scaling.
- Docs: new note `MGA4-R1` for the MIRO multi-gas analyzer. This analyzer measures CO2, H2O, N2O and COS. The
  logging script `rECord` writes its data.
- Docs: the note `IRGA75-R2` lists the aliases `TEMP_DSI`, `PRESS_DSI` and `LI75DS_STATUS_CODE`.

## v2.0.3 | 28 Jun 2026

- Fixed: the avoid-duplicates check scanned the whole output folder (`file_id='*'`), so plots, logs and settings
  counted as candidates. Files are keyed by name, so each run's identically named plots (e.g. the `stats_agg_*.png`
  set) collided across run folders and filled the log with false "duplicate filename" lines. The search now matches
  only converted data files (`{site}_*.csv*`).

## v2.0.2 | 28 Jun 2026

- Changed: every `bico.settings` bico writes now has one canonical structure (sections, comments, key order). The
  per-run snapshot written to the output folder previously used a different, flat `key=value` dump; it now renders
  from the same packaged template as Export/Save. The snapshot holds only user settings (a ready-to-rerun file); the
  run's derived values (run id, resolved output dirs, version) stay in the run log. The packaged `bico.settings` was
  also tidied with a header banner and grouped comments.

## v2.0.1 | 28 Jun 2026

- Fixed: the TUI **Export…** could write an incomplete or stale `bico.settings`. It updated only keys already present
  in the template and preferred a (possibly old) settings file in the destination, so newer keys such as
  `num_processes` were silently dropped while legacy/removed keys (`file_ext`, the reference-only `dir_server_*`
  entries) were carried forward. Settings are now written from a whitelist of the real user keys: Export always
  renders from the canonical packaged `bico.settings`, appends any user setting the template is missing, and drops
  derived/runtime and legacy keys (and a section header once all its settings are dropped). Save does the same in
  place, so re-saving cleans an old settings file.
- Fixed: the TUI **Test run** converted the first file matching the filename glob, ignoring the Start/End date and
  minimum size. It now uses the same file set the real run would (glob + time range + min size), so it converts a
  file that is actually in range.
- Fixed: a variable defined in the settings but absent from the binary converts to all-missing values, making numpy
  emit "Mean of empty slice" warnings to stderr. Under the TUI that stderr is the terminal Textual draws to, so the
  warnings corrupted the live display. `ops.stats.calc` now reports such variables by name through the log (shown in
  the TUI, saved to the run log) and silences the redundant raw numpy warning. Worker/TUI stderr is kept clean only
  when a UI is attached; headless runs keep warnings visible. Added `tests/test_stats.py`.

## v2.0 | 27 Jun 2026

### New terminal UI (replaces the PyQt5 GUI)

- Replaced the PyQt5 GUI with a [Textual](https://textual.textualize.io/) terminal UI. Dropped `pyqt5`/`pyqt5-qt5`,
  added `textual`. It needs no display server, so it works over SSH. Start with `uv run bico -t` (or `uv run bico`);
  the headless CLI (`-f`/`-d`/`-a`) is unchanged. UI code lives in `bico/tui/` and loads lazily, so the core and
  tests stay UI-free.
- Settings panel (Instruments / Raw data / Output / Run) on the left, live console on the right, in a dark,
  scroll-free layout that adapts to terminal size. During a run, a progress bar, per-file status lines, and a live
  plot update as each file finishes.
- Workflow: **Validate** (`v`) gates **Run** (`r`), **Test run** (`t`) does a dry conversion of the first file, and
  **Detect dates** (`d`) fills the date range from the source files. Folder pickers, drag-and-drop, and an in-app
  help overlay (`h`) round it out. Full key bindings are in the
  [README](README.md#start-the-tui-terminal-ui).

### Faster, parallel conversion

- Conversion is ~2.7x faster (432k rows in ~7.6s instead of ~20.8s) via a precomputed per-datablock plan and
  `int.from_bytes`. Output is byte-for-byte identical to known-good earlier bico releases (around 1.6.0), verified
  across 7 cases (24 files) spanning 6 sites: CH-DAV, CH-AWS, CH-CHA, CH-DAS, CH-LAE, CH-OE2.
- Files now convert in parallel, one per worker up to about the CPU count; single-file or single-worker runs fall
  back to sequential, and a failing file no longer aborts the run. `num_processes` overrides the worker count.

### Tooling: `uv` and Python 3.12

- Moved dependency management from `poetry` to [`uv`](https://docs.astral.sh/uv/): PEP 621 `pyproject.toml`,
  `uv.lock` replaces `poetry.lock`. Set up with `uv sync`.
- Minimum Python is now 3.12 (was 3.9). Updated `pandas` (1.3.4 -> 2.x), `numpy` (1.21.2 -> 1.26.x),
  `matplotlib` (3.5.0 -> 3.8+), `pytz` (2021.3 -> 2024+).
- Fixed pandas 2.x compatibility: `DataFrame.append()` -> `pd.concat()` in `ops.stats.calc`, keyword-only
  `DataFrame.pivot()` in `ops.vis.availability_heatmap`, and removed deprecated `pd.read_csv` arguments.
- Fixed matplotlib compatibility: `Axes.plot_date()` -> `Axes.plot()` and `Tick.label` -> `tick_params(labelsize=...)`
  in `ops.vis`.
- Added a `pytest` suite (`tests/`): a golden-file conversion test, the short/missing data-block fill case (IRGA72
  16-vs-26-byte), and a version-sync check between `pyproject.toml` and `bico/settings/_version.py`. Run with
  `uv run pytest`.

### Settings, files, and project layout

- Removed the separate "file extension" setting; the search pattern now comes from the filename datetime format. A
  name that matches the pattern but not the format is skipped instead of aborting the run. Start/end dates are
  inclusive on both ends. Default `num_processes` is now `1`.
- The source folder is searched recursively (subfolders included). If the same filename turns up in more than one
  subfolder, the larger file is converted and the duplicate is logged and skipped.
- Log files use an aligned `time | LEVEL | message` format, and the logger resets per run so each run gets its own
  file.
- The settings file is now lowercase `bico.settings` (was `BICO.settings`); the headless CLI still finds a legacy
  `BICO.settings` case-insensitively. A run no longer rewrites the source settings file; it writes a snapshot into
  the output folder, and saving no longer persists derived/runtime keys.
- Source moved from `src/` to an installed `bico/` package with a `bico` console entry point. Run `uv run bico`
  (or `uv run python -m bico`) instead of `python src/bico.py`. **This changes how scheduled jobs invoke bico.**

## v1.6.11 | 20 Nov 2025

- Added: new datablock `HS50-R1` from the `rECord` logging script, used at site CH-AWS in 2025, and at CH-CHA since Aug
  2025
- Added: new datablock `IRGA72-R2` from the `rECord` logging script, used at site CH-AWS in 2025

## v1.6.10 | 13 Aug 2025

- Added: new datablock `IRGA72-R1` from the `rECord` logging script, used at site CH-CHA in 2025
- Updated datablock `IRGA75-R2` with additional variable naming variants
- Fixed logo and icon

## v1.6.9 | 17 Jun 2025

- File searches are now case-sensitive, utilizing `.fnmatchcase()` for all file extension searches (
  `ops.file.SearchAll.search_all`)
- Font in logo is now lowercase

## v1.6.8 | 9 May 2025

- Added datablock `IRGA75-R2` from the `rECord` logging script
- Updated datablock `IRGA75-R1`

## v1.6.7 | 30 Sep 2024

- Fixed bug where the script would crash when there were inconsistencies or errors in the raw binary stream during the
  conversion of `GA_DIAG_CODE`. The crash was found in file `2021111013.X00` when extracting `SIGNAL_STRENGTH` from
  `GA_DIAG_CODE` and occurred most likely because of an erroneous raw binary file. In case an error (`ValueError`)
  occurs when trying to read `SIGNAL_STRENGTH`, the value is now set to `-9999`. Among many files over many years and
  sites, `2021111013.X00` was so far the only file where this error occurred.

## v1.6.5 | 8 Apr 2024

- Added: new datablock `QCL-B`, used at site CH-CHA in 2012
- Added: new datablock `QCL-D`, used at site CH-CHA in 2009

## v1.6.4 | 7 Apr 2024

- Updated env: `PyQt5` needed specific declaration to work in `poetry` env
- Now showing all members when clicking on drop-down menus

## v1.6.3 | 21 Mar 2024

- Fixed version number

## v1.6.2 | 21 Mar 2024

- Added info about missing `AGC` value from IRGA to datablock info `IRGA75-R1.md`
- Added new site `CH-FOR`, `CH-HON` and `CH-TAN` to site selection

## v1.6.1 | 7 Feb 2024

### Addition of new datablock info files

Added info about datablocks recorded by the `rECord` data logging script. These files are already logged in ASCII
format and thus they do not need to be converted. Info about these files is stored in `bico`, to keep them close
to where info about other datablocks are stored, all in one place. Thus, these files are informational only and are
not used for binary conversions.

- Added: new datablock info file `R350-R1.md`
- Added: new datablock info file `IRGA75-R1.md`

## v1.6.0 | 14 Nov 2023

- Added: new datablock `R350-B`. As it turns out, this datablock was already relevant for R3-50 data logged from
  2017 onwards. Up to now we used the `R350-A` datablock for these data. The difference is that `R350-B` also
  records the status address and status data, similar to `HS50-A`. The size of the datablock is 12 Byte, old data
  that were converted using the `R350-A` datablock instead of `R350-B` still produced correct data for wind and
  sonic temperature.
- Added pdf `r3-50-manual_200502.pdf` to folder `/docs`. This is the manufacturer manual for R3-50 sonic anemometers
  from Feb 2005.
- Updated links to GitHub repo.

## v1.5.1 | 21 Oct 2023

- Moved repo to GitLab: https://github.com/holukas/bico

## v1.5.0 - 26 Jun 2023

- Added: new datablock `QCL-L`, used at site CH-LAE in 2005
- Added: new datablock `QCL-ISO`, used at site CH-LAE in 2008 (uncertain format)
- Added: new datablock `QCL-L2`, used at site CH-LAE in 2005 (uncertain format)
- Added pdf `sonicread_20190503.pdf` to folder `/docs`. This document describes the logging software
  `Sonic Anemometer Data Aquisition Program` (`sonicread`) used for eddy covariance raw data since 2004 (ongoing).
  Contains some info about data columns and their conversion to proper units.
- Added pdf `qcldoc_20200515.pdf` to folder `/docs`. This document describes the logging software
  `Quantum Cascade Laser (QCL) Data Aquisition Program` (`qclread`) used for Aerodyne QCL instruments and
  contains some info about column order.
- Added pdf `lgrdoc_20180601.pdf` to folder `/docs`. This document describes the logging software `Los Gatos
  Research (LGR) Data Aquisition Program` (`lgrread`) used for Los Gatos LGR instruments and contains some
  info about column order.
- Changed: more padding/width for comboboxes to avoid text cutoffs

## v1.4.0 - 15 May 2023

- Now using `poetry` for dependency management (instead of `conda`)
    - The package versions for `pandas`, `numpy`, `matplotlib` and others remain the same as before
- Removed: `start_bico.py` (is no longer used)
- Removed: `environment.yml` (is no longer used)

## v1.3.0 - 11 Aug 2022

- Added: new datablock `QCL-C3`
- Added: More descriptions in GUI about what numbers mean, e.g. using `0` for `Row Limit Per File`
- Improved: Better (clearer) plotting of high-res data
- Changed: Hi-res and aggregated plots do not use scientific notation (e.g., `1e9`) or an offset (e.g., `+1e9`)
- Updated links in sidebar
- CRITICAL FIX: In `bin.py`, the return of line `self.check_if_dblock_size_zero(dblock_true_size=dblock_true_size)`
  was not stored in any variable, therefore this check seems to not have worked. Line was changed to
  `end_of_data_reached = self.check_if_dblock_size_zero(dblock_true_size=dblock_true_size)`. Then indentation was
  removed for the following break command `if end_of_data_reached: break # Stop for loop` to really stop the
  for-loop. I assume this does not have major implications on the conversion but only acts as an additional
  check if data are still available.

## v1.2.3 - 7 Dec 2021

- Fixed: Script folder was wrong when running from CLI

## v1.2.2 - 7 Dec 2021

- Added: CLI flag `-a` to avoid duplicates when converting files.
  Is only considered if script is started via CLI.
- Added: CLI flag `-d` to convert only the most recent number of days, e.g. `-d 3` to convert files from
  the last 3 days. Is only considered if script is started via CLI.
- Changed: Settings file is now called `BICO.settings`

## v1.2.1 - 5 Dec 2021

- Added automatic detection of working directory

## v1.2 - 5 Dec 2021

- Included CLI support for automatic script execution without GUI
- Code refactoring: separated the conversion functions (`BicoEngine`) from GUI (`BicoGUI`)
- Added: new datablock `QCL-C2` (used at CH-DAV)
- Changed: switching back to `conda` for dependency management

## v1.1 - 14 Nov 2021

- `BICO` is now using `poetry` for dependency management and packaging
- The virtual env created by `poetry` is specific to `BICO` and stored alongside the source code in folder `.venv`
- Updated Python version to 3.9.7, packages were updated to their newest versions
- Removed `conda` env
- Renamed source code folder to `src`
- Adjusted folder structure
- Added support for CLI execution
- Solved some minor warnings

## v1.0 - 20 Sep 2021

- Updated version number to 1.
- bug: removed small naming bug in `HS100-A.md` (`SA_DIAG_TYPE`, `SA_DIAG_VAL`)
- bug: `QCL-A3` was incorrectly labelled `QCL-A` in converted raw data files

## v0.5.2 - 17 Mar 2021

- added: datablock `IRGA72-A-GN1.dblock`

## v0.5.1 - 4 Mar 2021

- added: datablock `IRGA72-B-GN1.dblock`
- added: link to datablock descriptions
- the BICO run id is now shown in the "BICO finished." text message
- some minor text adjustments, clarifications in datablock descriptions

## v0.5.0 - 23 Feb 2021

- bug: wrong number of bits for SIGNAL_STRENGTH in `IRGA72-B.dblock`
- bug: reading order for extracted variables was wrong in `IRGA72-B.dblock`
- bug: wrong number of bits for AGC in `IRGA75-A.dblock` and `IRGA75-A-GN1.dblock`
- bug: reading order for extracted variables was wrong in `IRGA75-A.dblock` and `IRGA75-A-GN1.dblock`
- changed: the `'apply_gain'` option for `SIGNAL_STRENGTH` in IRGA72 datablocks was changed
  from `6.6666666666666666` to `6.67` to be more in line with their manual. This means that
  the max signal strength that can be reached is `100.05`:
    - `IRGA72-A.dblock`
    - `IRGA72-B.dblock`
- added: median is now also shown in hires plots
- added: link for CHANGELOG

## v0.4.0 - 15 Feb 2021

- changed: For QCL and LGR instruments, PRESS_CELL in Torr is now converted to hPa.  
  For the conversion, the parameter  
  `'apply_gain': 1.33322368` was used (was previously set to `1`).   
  **The following .dblock files are affected:**
    - LGR-A.dblock
    - QCL-A.dblock
    - QCL-A2.dblock
    - QCL-A4.dblock
    - QCL-C.dblock
    - not changed: QCL-A3.dblock because it does not record pressure
- changed: CHANGELOG is now a markup file (.md)

## v0.3.2 - 12 Feb 2021

- fixed: GUI now shows correct date for version

## v0.3.1 - 12 Feb 2021

- small bug: `IRGA75-A-GN1.dblock`: `datablock` was incorrectly named `IRGA75-A`
- added: CHANGELOG.txt

## Ideas

- TODO LATER parallelize, multiprocessing?
  `
  import multiprocessing as mp
  print("Number of processors: ", mp.cpu_count())
  `
