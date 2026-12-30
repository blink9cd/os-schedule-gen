# Changelog

Notable changes to this project, newest first.

## 0.5.2 - 2026-12-29

### Fixed

- Rejected trailing dots in job names and Task Scheduler task names, and tightened Windows
  `cmd.exe`/`.bat`/`.cmd` detection against whitespace and surrounding quotes.
- Appended internal module paths to `sys.path` instead of prepending them, and included the
  tool root in `src/sched_cli.py` so running under `python -P` resolves `os_schedule_gen`
  cleanly.
- Isolated `--install` and `--uninstall` rendering to the single resolved target, deferred
  Task XML warnings until rendering succeeds, and hardened `schtasks`/`systemctl` path
  pinning and `dir_fd` collision reporting.

### Documentation

- Clarified that `--working-directory` requires a POSIX path for `systemd`, `launchd`, and
  `cron`, and that `--log-dir` requires an absolute POSIX directory.
- Aligned `--help`, `README.md`, and vendored test docstrings with current CLI options,
  default descriptions, and validation rules.

## 0.5.1 - 2026-12-26

### Fixed

- Derived `log_paths` from `state_dir` before calling `validate_launchd_inputs(...)`, so
  library callers passing a relative or control-character `state_dir` cannot bypass validation.
- Pinned `systemctl` (`/usr/bin/systemctl`, `/bin/systemctl`, or explicit refusal) and
  `schtasks` (`%SystemRoot%\System32\schtasks.exe`, rejecting UNC, device, relative,
  control-character, and `..` paths) instead of invoking bare command names.

### Changed

- Trimmed `os_schedule_gen.py` to 494 lines and cleaned internal test tags and stale Python
  floor comments.

## 0.5.0 - 2026-12-26

### Added

- Opt-in `--install`, `--uninstall`, and `--apply` modes for writing and managing generated
  schedules directly.

### Changed

- Hardened install/uninstall `dir_fd` operations, cross-platform absolute-path checks, and
  Windows `cmd.exe`/`.bat`/`.cmd` target handling.

## 0.4.0 - 2026-12-17

### Added

- `pip` / `pipx` packaging: `pyproject.toml` now installs the `os_schedule_gen` package
  and exposes the `os-schedule-gen` console script, so both the CLI and
  `import os_schedule_gen` work without editing `sys.path`.
- CLI `--env KEY=VAL` (repeatable) and `environment=` on `build_systemd_units` and
  `build_cron_line` (refused for `task-xml`, which has no per-action environment in
  schema 1.4, and refusing `PATH` in favor of `--path-env`).
- CLI `--stdout` (mutually exclusive with `--output-dir`; raw for single files,
  `--- <name> ---` headers for multi-file runs, Task XML decoded to UTF-8) and automatic
  creation of missing `--output-dir` directories after validation passes.
- Hourly (`--every-hour` / `HourlySchedule`), interval (`--every-minutes` /
  `IntervalSchedule`, 1..1440 minutes), and multi-day (repeatable `--day` /
  `MultiDaySchedule`) schedules across CLI and library builders.

### Changed

- The default run-time ceiling (`RUN_TIME_LIMIT_HOURS`, `RUN_TIME_LIMIT_SECONDS`, and
  `--time-limit-minutes`) increased from 3 hours to 4 hours (240 minutes, 14400 seconds).

### Documentation

- Added sample `.timer` and `.crontab` output to `README.md`.

## 0.3.0 - 2026-12-07

### Added

- `build_launchd_plist` now accepts `environment=` to write extra variables into
  `EnvironmentVariables` beside `PATH`, refusing a mapping that sets `PATH` itself.
- `build_launchd_plist` now accepts `apps=` (with the new `associated_entry`, `ASSOCIATED_KEY`,
  and `NO_APPS` helpers) to write `AssociatedBundleIdentifiers` so macOS System Settings' Login
  Items groups the agent under its app.

### Changed

- The default run-time ceiling (`RUN_TIME_LIMIT_HOURS`, `RUN_TIME_LIMIT_SECONDS`, and
  `--time-limit-minutes`) is now 3 hours (180 minutes, 10800 seconds).
- `systemd_unit_dir` now ignores a relative `XDG_CONFIG_HOME` and falls back to `~/.config`,
  matching the XDG Base Directory Specification.

### Fixed

- `render_task_xml` now refuses control characters (every C0 control other than tab, plus DEL)
  in all rendered string fields and `AtLogon.user_id`, refuses blank `AtLogon.user_id` values,
  and rejects `bool` or non-integer `RepeatEvery.minutes`.
- `WeeklySchedule`, `DailySchedule`, and `build_systemd_units` now reject non-integer numeric
  values (such as floats) for hours, minutes, and `time_limit_seconds`.
- `associated_entry` now refuses a bare `str` or `bytes` instead of iterating it character by
  character.
- `build_launchd_plist` now always renders `state_dir`-derived log paths with POSIX forward
  slashes even when generated on Windows.
- Running `os_schedule_gen.py` under `python -P` (safe path mode) now resolves its own root
  directory instead of failing to import `os_schedule_gen`.

### Documentation

- Documented `environment=`, `apps=`, `associated_entry`, and the three-hour default time limit
  in `README.md`, and updated comments, docstrings, and sample commands across the repository.

## 0.2.1 - 2026-11-10

### Changed

- The license is now two files. `LICENSE` holds the GNU AGPL v3 text exactly as the Free
  Software Foundation publishes it, so GitHub and other tools recognize it. `NOTICE` holds
  the copyright line and the "or any later version" grant. The terms are unchanged:
  AGPL-3.0-or-later.

## 0.2.0 - 2026-11-02

### Fixed

- `build_launchd_plist` and `launchd_plist_path` now raise `ValueError` for a label outside
  the set a systemd unit name is held to (letters, digits, `.`, `_`, and `-`, starting with a
  letter or digit). A label such as `../../etc/x` used to produce a plist path outside
  `~/Library/LaunchAgents`. The command line was not affected: `--name` was already held to
  that set.
- `build_task_xml` now raises `ValueError` for a `task_name` that is not a task path: a
  leading `\`, then `\`-separated segments, each in that same set. A `..` segment, an empty
  segment, or markup such as `<Evil/>` used to be accepted. The command line was not affected,
  since it builds the name from `--name`.

### Changed

- `--help` no longer prints `(default: False)` beside `--force`. When `--force` is omitted,
  the parsed value is now `None` rather than `False`; a caller of `build_parser` that tests
  it for truth sees no difference.
- The vendored `help_formatter` gains `UnsetHidingFormatter`, which this project does not
  use.

### Documentation

- The README has an install section that creates a virtual environment, with the Windows
  commands beside the POSIX ones, and the test instructions use it.
- A new README section removes a job from each scheduler: Task Scheduler, a systemd user
  timer, a launchd agent, and a crontab line.
- The launchd steps now show creating the `--log-dir` directory, which the tool does not
  create, and say where a `$HOME` in that option expands.
- Comments, docstrings, the `--help` description, and the vendored libraries' documents were
  reworded for readers new to the project.
- `pyproject.toml` no longer carries configuration for checks that do not ship with this
  repository.

## 0.1.0 - 2026-10-27

- Initial release.
