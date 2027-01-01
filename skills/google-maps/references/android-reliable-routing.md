# Android 16: exact selector recovery and verified route transitions

Use this guide for multi-step Google Maps routing when navigation crosses a place card, route modes, transit options, and stop lists. It supplements android-directions.md. These observations come from phone-cli 0.7.6 and Google Maps 25.11.01.735126028 on an Android 16 (API 36) Pixel 8 x86_64 emulator, signed out with location services off. This is emulator evidence, not real-phone certification.

## Observe before acting

1. Open Maps using **phone open com.google.android.apps.maps**, then obtain a stable **phone snapshot --json**. Loading spinners, route cards, and permission prompts are separate states. Verify the current app before touching the screen.
2. Inspect each candidate's actual JSON field: text, desc, res, and the current ref. The Markdown snapshot renders both text and desc in a human-readable label, so the printed label alone is insufficient to choose a selector type.
3. In this tested build, the unsigned-in home search box is an EditText with desc = "Search here" and no text. Consequently, **phone tap --text "Search here"** returned not_found, while **phone tap --desc "Search here"** succeeded. Do not report this as a driver defect: these selectors intentionally match different attributes.
4. After opening the search box, use **phone type "<query>"**, press Enter, and verify the resolved place title before reading ratings or directions. If an unexpected account or location prompt appears, stop or dismiss it without enabling services.

## Dynamic travel-mode labels are exact by default

Driving, transit, and walking labels are full accessibility descriptions, for example "Transit mode: 13 minutes" and "Walking mode: 1 hour 14 minutes".

- **phone tap --desc "Transit mode:"** is not a prefix search. It returned not_found because exact matching is the default, despite the Markdown snapshot displaying a longer matching description.
- Take a fresh **phone snapshot --json**, select the one element whose desc starts with the intended mode followed by " mode:", and use its current ref. A ref such as e45 is an example, not a reusable identifier. Alternatively pass the entire current desc string to **phone tap --desc**.
- Confirm with another snapshot that the intended mode element has selected = true. A successful tap response alone does not prove the route changed.
- Durations are live. Never hardcode a duration as if stable. If the mode is "not available", report it as unavailable for the particular itinerary rather than silently substituting a different mode.
- In transit mode, distinguish real public transport choices from ride-service alternatives and disruption notices. A tab duration does not prove all listed trips have the same duration.

## Stale refs and duplicated descriptions

- After a screen transition, a previously observed ref may return stale_ref with a fresh screen. This is a correct safety rejection, not a reason to reuse the stale ref. Reselect from the fresh screen and retry once for read-only navigation; stop if still unstable.
- If an accessibility description appears on both a button and a child, such as "Directions to <place>", a desc selector can return ambiguous_match. Identify the right control from role, bounds, and the latest ref. Use a selector index only after verifying the duplicate order.
- Never blindly retry submission, payment, booking, calling, review posting, turn-by-turn Start, or any other consequential action. Inspect resulting state and obtain permission where appropriate.

## Verify named endpoints and waypoint order

For deterministic routes use the official Google Maps directions link documented in android-directions.md. Open Maps first, then the link, and verify both a Start location and a Destination label with the intended names before recording route data.

1. Read the selected mode, duration, distance and relevant route options. Road closure advisories can change a live route.
2. For named stops, add the waypoints parameter and verify the intermediate location actually appears in order. In this test, Times Square to Central Park Zoo via Grand Central displayed the stop and "Transit mode: not available". For transit with a waypoint, evaluate legs separately; do not claim the app computed a multi-stop transit itinerary.
3. To reverse a route, identify "Swap start and destination" in a fresh snapshot, tap it, and then verify the reversed start and destination names. Do not infer success from the tap acknowledgement.
4. When comparing modes, change only one mode at a time and inspect selected state after each change. Do not mix the tab's live duration with a different route card.

## Public place details without account access

For a named public place, verify title, rating/review count, category, open status and any wheelchair-accessibility marker directly from the screen. An accessibility pictogram is a signal, not a guarantee for every entrance or area. Do not infer hours for dates not displayed.

## Evidence and privacy

Record each exact CLI command, UTC time, exit code, elapsed milliseconds, relevant screen state, and after-action verification. Count not_found, ambiguous_match and stale_ref as unsuccessful attempts even when subsequent recovery works. Compare the same objective before and after following the guide; scripted demonstrations are not randomized agent studies.

State device type, Android version, Google Maps version and CLI version. Remove personal accounts, local device identifiers, tokens, passwords, emails, phone numbers and precise personal locations from public logs. A successful emulator run does not establish real-phone verification.

See [redacted Android 16 execution evidence](android-reliable-routing-evidence.md) for full command receipts, the evaluator regression and baseline/after-guidance comparisons.