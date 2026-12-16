# Changelog

All notable changes are recorded here, newest release first. Versions follow
[Semantic Versioning](https://semver.org/). Dates use America/Los_Angeles.
The history before this initial versioned snapshot remains in Git.

## [1.18.0] - 2026-12-15

### Added

- Activate r/suppressed_news delivery to @r_suppressed_news hourly at minute 00 UTC.

## [1.17.0] - 2026-12-02

### Added

- Add r/ihatethissmug alongside r/hatethissmug as a database-backed source for @r_hatethissmug, using its existing hourly schedule at minute 16 UTC.

## [1.16.1] - 2026-11-25

### Fixed

- Restore the main Telegram feed rotation so the Go worker selects a fresh channel for each promotion, including channels with missing first-post dates.

## [1.16.0] - 2026-11-19

### Added

- Schedule the GTA VI channel from r/gta6 hourly at minute 00 UTC.
- Schedule the GTA6unmoderated channel from r/GTA6unmoderated hourly at minute 00 UTC.

## [1.15.0] - 2026-11-14

### Added

- Schedule the database-backed Arras.io channel hourly.

## [1.14.0] - 2026-11-14

### Added

- Schedule the database-backed r_ultrakillmemes channel hourly.

## [1.13.1] - 2026-11-14

### Fixed

- Skip Reddit submissions with removal metadata in Go and retained Python without fetching absent optional fields.

## [1.13.0] - 2026-11-13

### Added

- Make Go the default worker and scheduler; retain Python in the language implementations collection with explicit launch commands and compatible shared configuration.

## [1.12.1] - 2026-11-13

### Fixed

- Publish the separate full 48-hour Go support picture report, including five natural anniversaries, two natural subscriber milestones, nine guarded live checks, and CPU/memory distributions. Preserve the earlier comparison and retain receiver failures and held anniversary deliveries in the results.
- Add remote-only compilation of opt-in support checks and independent verification of the actual report inputs. These maintenance changes do not repair the production receiver index conflict or resend uncertain deliveries.

## [1.12.0] - 2026-11-11

### Added

- Allow a separately authorized fixed 48-hour Go support follow-up while preserving original 24-hour benchmark windows.

## [1.11.0] - 2026-11-11

### Added

- Activate r/hatethissmug delivery to @r_hatethissmug hourly at minute 16 UTC.

## [1.10.0] - 2026-11-09

### Added

- Select the explicitly authorized full corrected-Go window in the comparison while retaining the failed original as separate evidence.
- Distinguish the corrected Go anniversary sweep's inherited uncertainty from new delivery uncertainty, retaining the recorded partial task outcome and prior sent checkpoints.
- Publish the verified full 24-hour corrected-Go comparison image and inspectable summaries; preserve the six other measurements, recorded failures and missing-component exclusions.

## [1.9.0] - 2026-11-08

### Added

- Allow explicitly authorized corrected-runtime measurements in separate 24-hour campaigns while preserving the original experiment evidence.

## [1.8.0] - 2026-11-08

### Added

- Add a verified single-image comparison and portable aggregate data for seven fresh live runtime windows, with coverage and reliability limitations.

## [1.7.1] - 2026-11-07

### Fixed

- Keep Go TLS protocol negotiation consistent with its HTTP/1 transport.

## [1.7.0] - 2026-11-06

### Added

- Add a native Go implementation of the complete scheduled worker and cron workload for the fresh live comparison.

## [1.6.0] - 2026-11-05

### Added

- Add an independent plain C implementation for the live language comparison

## [1.5.0] - 2026-11-04

### Added

- Add an independent native C++ implementation for the live language comparison

## [1.4.0] - 2026-11-03

### Added

- Add an independent native Swift implementation for the live language comparison

## [1.3.0] - 2026-11-02

### Added

- Add an independent Rust implementation and release-build workflow for the live language experiment.

## [1.2.2] - 2026-11-01

### Fixed

- Prepare the main Python implementation for CPython 3.15.2 without changing application dependency versions.

## [1.2.1] - 2026-11-01

### Fixed

- Exclude post-deadline resource usage when a live benchmark collector resumes late.

## [1.2.0] - 2026-11-01

### Added

- Add opt-in live language benchmark instrumentation and fixed 24-hour resource measurement windows.

## [1.1.3] - 2026-10-31

### Fixed

- Move all main runs before minute 46 and extend only the necessary descending tail; preserve extra and technical schedules.

## [1.1.2] - 2026-10-31

### Fixed

- Restore the previous schedule outside minutes 34–45 and tidy only that main-run tail.

## [1.1.1] - 2026-10-31

### Fixed

- Restore the descending main-channel schedule, keeping extra runs and technical jobs unchanged.

## [1.1.0] - 2026-10-31

### Added

- Activate r/Lain delivery to @r_Lain_Sub hourly at minute 49 UTC.

## [1.0.9] - 2026-10-24

### Fixed

- Remove the unavailable alternative donation link from announcement footers and the pinned-message template; Patreon remains the only donation option.
- Fix the date in two anniversary failure tests so they remain valid after October 17.

## [1.0.8] - 2026-10-17

### Fixed

- Derive stable anniversary dates from successfully sent posts instead of the
  statistics collection start; allow explicit dates and handle February 29.
  Skip missing history and isolate invalid channels rather than aborting all sends.
- Deliver annual introductions featuring the main feed and community, with a
  deterministic paginated channel directory and direct text birthday notices.
  The daily sweep no longer depends on Reddit listings or media availability.
- Persist annually unique message plans, acknowledged Telegram IDs, and run
  outcomes independently of the queue cleaner. Resume rejected/unsent parts on
  later sweeps; hold interrupted or ambiguous sends for review rather than risk
  duplicates. Expose a read-only report/preview and keep test sends isolated.
- Propagate supply failures after reporting them so partial anniversary runs
  cannot be recorded as successful tasks. Preserve the original error if
  developer-chat reporting fails. No migration or historical replay is required.

## [1.0.7] - 2026-10-17

### Fixed

- Save newly crossed subscriber milestones before advancing statistics and retry
  pending announcements and forwards on subsequent six-hour sweeps. Forward the
  exact confirmed message IDs instead of calling an empty forwarding method.
- Run the statistics sweep without fetching Reddit first, prevent overlapping
  sweeps, isolate channel/reporting failures, and handle missing or zero history.
  Prefer the existing Reddit promotion format, with the channel and milestone
  first; use a plain milestone announcement when Reddit has no usable candidate
  or is unavailable before a posting attempt.
- Preserve existing milestone history without replaying old announcements. New
  delivery records retain attempt counts, confirmed IDs, and failure types in
  settings; no migration is required. A lost Telegram response can still leave
  an ambiguous send outcome.

## [1.0.6] - 2026-10-17

### Fixed

- Remove the duplicate r_signalis schedule entry so its hourly job is submitted once at minute 11.

## [1.0.5] - 2026-10-17

### Changed

- Stop scheduling 28 destinations where the bot lacks posting rights or membership access. Preserve their channel definitions for reactivation after admins request it in Town Hall and restore bot access.

## [1.0.4] - 2026-10-17

### Changed

- Keep only Patreon in the README appreciation section.

## [1.0.3] - 2026-10-17

### Fixed

- Release video temporary files before returning pipeline slots, including
  oversized rejections and interrupted uploads. A sender waiting on later API
  work can no longer retain old media outside the two-pipeline bound.
- Verify immediate cleanup with retained senders and inspect audio/video tracks
  in the file delivered by Telegram after local upload files have been removed.

## [1.0.2] - 2026-10-16

### Fixed

- Use cached listing fields to classify images, text, videos, galleries, and
  crossposts without fetching full post/comment trees for absent optional fields.
- Retain at most 25 candidates per listing page while preserving the configured
  total limit, ordering, and pagination. This reduces per-job metadata allocation.
- Add real-PRAW regression tests and live Reddit-image delivery checks that
  assert classification makes no additional post/comment API request.

## [1.0.1] - 2026-10-16

### Fixed

- Close media HTTP sessions after every job and share a verified TLS certificate
  context across Reddit and media connections.
- Stream video uploads from disk with python-telegram-bot 21.11.1 instead of
  buffering entire files. Limit complete video pipelines to two, copy audio
  during bounded ffmpeg muxes, and remove each sender's private temporary files.
- Bound metadata responses to 1 MiB and periodically collect dead job graphs
  and return unused native heap pages to the operating system.
- Add offline TLS and large-upload regression checks, application CI, and a
  whole-service resource recorder for the 500 MB normal / 1 GB spike targets.

## [1.0.0] - 2026-10-12

### Added

- Establish the first stable version of the existing Reddit-to-Telegram service.
- Require pull requests for every repository change, with an appropriate version
  bump, changelog entry, and release validation before merging.
- Add a release helper, a local guard against direct pushes to the default
  branch, and automatic GitHub releases from merged PRs.
- Include the recent live integration tests for actual Telegram delivery,
  Reddit supply, media processing, and resource cleanup on `@r_channels_test`.

### Fixed

- Include the recent fixes that close Telegram and Reddit HTTP clients, reuse
  the Telegram TLS certificate context, and bound media connection pools.
- Bound submitted jobs and simultaneous video uploads, drain work on shutdown,
  and limit native allocation arenas to reduce retained worker memory.

The recent application changes are recorded in commits
[69f4bdc](https://github.com/Fillll/reddit2telegram/commit/69f4bdc),
[1faf62e](https://github.com/Fillll/reddit2telegram/commit/1faf62e), and
[f4e8c34](https://github.com/Fillll/reddit2telegram/commit/f4e8c34).
