# Task 4 — checks in the browser, before and after (2026-12-01)

Tool: Playwright (Chromium) driving the real page. `before` = tag `baseline-p13`, `after` = branch
`fix/duration-feedback`. Supplied current time = 540 (09:00) in every case. The existing bookings
list was read from the page after every check.

| ID | Input (start, duration, room) | Before: decision / reason / message | After: decision / reason / message | Bookings shown after the check |
|---|---|---|---|---|
| U1 | 720, 0, open | Invalid input / `INVALID_DURATION` / Duration must be greater than zero. | same | 10:00–11:00 · occupied (600–660 min) |
| U2 | 720, 120, open | Available / `AVAILABLE` / The room is available. No booking has been saved. | same | unchanged |
| U3 | 720, 121, open | Invalid input / `TOO_LONG` / Choose a duration of 120 minutes or less. | Invalid input / `TOO_LONG` / **Duration is 121 minutes, but the maximum is 120. Enter a duration from 1 to 120 minutes.** | unchanged |
| U4 | 630, 60, open (overlap) | Unavailable / `OVERLAP` / This interval overlaps an existing booking. | same | unchanged |
| U5 | 720, 60, blocked | Unavailable / `ROOM_BLOCKED` / This room is blocked and cannot be used. | same | unchanged |
| U6 | 660, 60, open (adjacent, after) | Available / `AVAILABLE` / The room is available. No booking has been saved. | same | unchanged |
| U7 | 570, 30, open (adjacent, before) | Available / `AVAILABLE` / The room is available. No booking has been saved. | same | unchanged |

Only U3 differs, and only in the message text. The feedback element contained no HTML markup in any
case. At 390 px width the page has no horizontal overflow with the longer message.

Screenshots: `screenshots/before-121-minutes.png`, `screenshots/after-121-minutes.png`,
`screenshots/before-121-message.png`, `screenshots/after-121-message.png`,
`screenshots/after-120-minutes.png`, `screenshots/after-0-minutes.png`,
`screenshots/after-121-message-390px.png`.
