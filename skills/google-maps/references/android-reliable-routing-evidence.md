# Android 16 route-control evaluation and redacted hiring proof

## Environment and method

- Platform: Pixel 8 x86_64 emulator, Android 16 (API 36), not a real phone.
- App: Google Maps 25.11.01.735126028; signed out, location services disabled.
- Tool: phone-cli 0.7.6, local ADB transport, no Lusor Cloud or model key.
- Scope: public read-only maps search and routing, no calls, payments, accounts or navigation Start.
- Every CLI command, exit code, elapsed milliseconds and UI snapshot was recorded on the test machine. Below is a bounded redacted subset.

## Baseline and after-guidance comparison

Baseline attempts and recoveries were observed on the same emulator and Maps version, but are not randomized paired trials.

| Case | Baseline (observed) | After using verified selection guidance |
| --- | --- | --- |
| Maps search box | `phone tap --text "Search here"` returned `not_found` because the label was in `desc`, not `text`. | `phone tap --desc "Search here"` succeeded, followed by search input and Enter. |
| Transit mode | `phone tap --desc "Transit mode:"` returned `not_found` because the live description included a duration. | Read the complete current desc and use its unique live snapshot ref; the next snapshot confirmed Transit selected. |
| Directions button | `phone tap --desc "Directions to Central Park Zoo"` returned `ambiguous_match` (2 nodes). | Inspect role/bounds then select the current unambiguous button ref or confirmed index. |
| Screen transition | Tapping an earlier `e38` ref after a transition returned `stale_ref`. | Read the fresh snapshot included in the error and reselect the current intended control once. |

These are **observed selector and state-recovery behaviors**, not claimed defects in Lusor's code. Exact matching, ambiguity rejection and stale-ref errors are intentional safety features.

## Five-task guided evaluation

The first scripted harness run scored 1/5 because **our test parser** did not handle the Android UI's split fields (place name in `text`, Start/Destination markers in `desc`). We wrote a failing unit test, corrected our own parser and verified five unit tests passing. The full rerun below achieved 5/5. The initial harness bug is not attributed to Lusor and this is not a claimed causal 1/5-to-5/5 improvement from the Skill alone.

| Task | Result | CLI calls | Sum of CLI duration (ms) | Verified endpoint or behavior |
| --- | --- | ---: | ---: | --- |
| 1. T1-named-directions-mode-switch | PASS | 9 | 9640 | driving=Driving mode: 19 minutes, transit=Transit mode: 14 minutes, endpoints=['Times Square', 'Central Park Zoo'] |
| 2. T2-walk-vs-transit | PASS | 7 | 4179 | walking=Walking mode: 1 hour 14 minutes, transit=Transit mode: 13 minutes, endpoints=['Grand Central', 'Brooklyn Bridge'] |
| 3. T3-waypoint-routing | PASS | 3 | 1777 | stop_visible=True, transit_with_waypoint=Transit mode: not available, endpoints=['Times Square', 'Central Park Zoo'] |
| 4. T4-reverse-directions | PASS | 6 | 3701 | swapped_endpoints=['Brooklyn Bridge', 'Grand Central'] |
| 5. T5-accessible-museum | PASS | 3 | 2816 | museum=Metropolitan Museum of Art New York, place_markers=['4.8 stars (96,339)', 'Art museum', 'Wheelchair accessible'] |

Result: 5 of 5 tasks passed after correction to our verification harness. Live route durations and ratings change. This is not a general-agent or real-phone benchmark.

## Exact commands and execution receipts

Commands appear in their original run order. Each elapsed duration is from an individual CLI call, excluding pauses between calls and network wait loops. Commands are rendered with POSIX shell-safe quoting using Python shlex.join; verify every URL is passed as one argv item, not split at an ampersand. Snapshot refs such as e46 are session-dependent and must be reselected from a fresh snapshot when replaying on another device.

### T1-named-directions-mode-switch

Objective: Compare Times Square to Central Park Zoo by driving and transit. Status: PASS.

| # | CLI command | Exit code | Duration (ms) |
| ---: | --- | ---: | ---: |
| 1 | `phone open 'https://www.google.com/maps/dir/?api=1&origin=Times+Square+New+York&destination=Central+Park+Zoo+New+York&travelmode=driving' --platform android --json` | 0 | 668 |
| 2 | `phone snapshot --platform android --json` | 0 | 481 |
| 3 | `phone snapshot --platform android --json` | 0 | 1436 |
| 4 | `phone snapshot --platform android --json` | 0 | 1401 |
| 5 | `phone tap e46 --platform android --json` | 1 | 1432 |
| 6 | `phone snapshot --platform android --json` | 0 | 1399 |
| 7 | `phone tap e46 --platform android --json` | 0 | 1493 |
| 8 | `phone snapshot --platform android --json` | 0 | 886 |
| 9 | `phone snapshot --platform android --json` | 0 | 444 |

### T2-walk-vs-transit

Objective: Compare Grand Central to Brooklyn Bridge by walking and transit. Status: PASS.

| # | CLI command | Exit code | Duration (ms) |
| ---: | --- | ---: | ---: |
| 1 | `phone open 'https://www.google.com/maps/dir/?api=1&origin=Grand+Central+Terminal+New+York&destination=Brooklyn+Bridge+New+York&travelmode=walking' --platform android --json` | 0 | 430 |
| 2 | `phone snapshot --platform android --json` | 0 | 550 |
| 3 | `phone snapshot --platform android --json` | 0 | 752 |
| 4 | `phone snapshot --platform android --json` | 0 | 500 |
| 5 | `phone tap e46 --platform android --json` | 0 | 503 |
| 6 | `phone snapshot --platform android --json` | 0 | 914 |
| 7 | `phone snapshot --platform android --json` | 0 | 530 |

### T3-waypoint-routing

Objective: Verify Times Square via Grand Central to Central Park Zoo and unsupported transit with a stop. Status: PASS.

| # | CLI command | Exit code | Duration (ms) |
| ---: | --- | ---: | ---: |
| 1 | `phone open 'https://www.google.com/maps/dir/?api=1&origin=Times+Square+New+York&destination=Central+Park+Zoo+New+York&travelmode=driving&waypoints=Grand+Central+Terminal+New+York' --platform android --json` | 0 | 439 |
| 2 | `phone snapshot --platform android --json` | 0 | 496 |
| 3 | `phone snapshot --platform android --json` | 0 | 842 |

### T4-reverse-directions

Objective: Swap named route start and destination, verify reversal. Status: PASS.

| # | CLI command | Exit code | Duration (ms) |
| ---: | --- | ---: | ---: |
| 1 | `phone open 'https://www.google.com/maps/dir/?api=1&origin=Grand+Central+Terminal+New+York&destination=Brooklyn+Bridge+New+York&travelmode=transit' --platform android --json` | 0 | 451 |
| 2 | `phone snapshot --platform android --json` | 0 | 529 |
| 3 | `phone snapshot --platform android --json` | 0 | 824 |
| 4 | `phone snapshot --platform android --json` | 0 | 418 |
| 5 | `phone tap e166 --platform android --json` | 0 | 473 |
| 6 | `phone snapshot --platform android --json` | 0 | 1006 |

### T5-accessible-museum

Objective: Inspect a public museum's rating and wheelchair marker signed out. Status: PASS.

| # | CLI command | Exit code | Duration (ms) |
| ---: | --- | ---: | ---: |
| 1 | `phone open 'https://www.google.com/maps/search/?api=1&query=Metropolitan+Museum+of+Art+New+York' --platform android --json` | 0 | 522 |
| 2 | `phone snapshot --platform android --json` | 0 | 708 |
| 3 | `phone snapshot --platform android --json` | 0 | 1586 |

## Limits and privacy

- Successful taps are followed by fresh snapshots to verify selected modes and correct origin/destination labels.
- Some tasks use Google Maps deep links; this tests real Android app state, not a general conversational agent planning benchmark.
- Before and after are procedural recovery examples, not a blinded head-to-head agent benchmark.
- No production `phone-cli` bug or Rust fix is claimed by this PR. This contribution improves the tested App Skill workflow and its documentation.
- The emulator is not a real phone. Lusor's verified catalog requires separate maintainer real-device validation.
- Personal email, phone numbers, local machine paths, credentials, tokens, session IDs, raw screenshots and private account data are intentionally absent.