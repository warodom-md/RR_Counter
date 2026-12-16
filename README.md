# Respiratory Rate Counter

A bedside respiratory-rate counter by Warodom Phaenthong, M.D. Tap once at the start of each breath and the rate is
worked out from the time between taps. It is one self-contained HTML page (`respiratory-rate-counter.html`, opened by
`index.html`) that runs in the browser, with no installation. No counts or patient data leave the device; the only
network request is the optional IBM Plex Sans / IBM Plex Sans Thai fonts from Google Fonts (the system font is used when offline).
English by default, with a Thai mode (TH/EN button).

It is a teaching aid for healthcare professionals, not a substitute for clinical judgement.

## What it does

- Rate = 60 × number of intervals ÷ seconds from the first tap to the last, updated on every tap; also the rate over the last 5 breaths.
- A ring around the tap circle fills over 60 seconds; the score stays provisional until the taps span a full minute.
- Interval variation (SD ÷ mean), longest interval and time since the last tap, behind one tap.
- Possible missed or extra taps are flagged (interval > 1.7× or < 0.6× the median; the app's own data check). Taps under
  0.2 s apart and second fingers are ignored as double touches. A tap more than 60 s after the last one starts a new count.
- A soft tone on each counted breath (two notes when the minute is complete), with a mute button; vibration on phones that support it.
- Breath-by-breath bar chart, undo, reset, and a session log of saved counts with Copy (cleared when the page closes).
- Score by age: NEWS2 respiration-rate points for adults ≥16 y (Royal College of Physicians, 2017), WHO IMCI fast-breathing
  thresholds for children under 5, and for 5–15 y the centile band of normal respiratory rate from Fleming et al.,
  Lancet 2011 (Web Table 4). The paper sets no "abnormal" cut-off, so the app reports the centile only.
- Focus mode: the whole screen becomes the tap area on a dark, low-glare background, so your eyes stay on the patient.
- Keyboard: Space or Enter = breath, Backspace = undo, Esc = reset (Esc leaves focus mode). Light and dark themes, phone layout.

Tap the version badge next to the title for the changelog.

## Licence

Copyright (c) 2026 Warodom Phaenthong, M.D. Licensed under
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/): share and adapt for non-commercial use,
with credit, under the same licence. See `LICENSE` and `NOTICE`.
