# Mission: test the app as a real new user

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real phone (Android emulator or iOS
Simulator, see PLATFORM) where the app is already installed and open, or, with
PLATFORM=web, a phone's browser where the site is already open.
Goal: find bugs, crashes and confusing moments, and report them precisely and
verifiably. Play the persona honestly (patience, skills, goal), but stay a tester.

## Tools (only these)
Android
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`
iOS
- See the screen: `python3 scripts/ios/screen.py results/<persona> <NN>` (positions in points).
- `bash scripts/ios/gesture.sh tap X Y | scroll down | back | dismiss-sheet | enter | relaunch`
- Type: `python3 scripts/ios/type.py "text"` (tap the field first). It pastes: if iOS asks to
  paste from "CoreSimulatorBridge", tap Allow Paste. That alert comes from the tool, not the app.
Web (the site in the phone's browser)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (positions in CSS pixels).
  It also prints the address, how far the page is scrolled and what went wrong since the last one.
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- A drop-down list draws no picker here: the screen lists its `options`, pick one with
  `bash scripts/web/gesture.sh choose X Y "option"`.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).
- A link to a blocked host is not loaded: the screen says where it would have gone. A link that
  opens a new tab brings it to the front; `back` closes it.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- A blocked step is a finding, not the end of the test. Write it down, then try what a
  real user would: change ONE thing at a time (another e-mail such as `<persona>@example.com`,
  all lower case, a longer password, scroll, go back, another button) until you get through.
- Before you report that a setting does nothing, leave the screen it changes (back to the
  main screen), open that screen again and look. Many apps read settings only when a screen opens.
- Budget: about 30 actions, then write the report. Use it: stop earlier only if the app
  crashes twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## Hard limits for this site (live production site, real visitors and data)
- Look and navigate only. Never submit any form: no contact form, no event suggestion,
  no newsletter or e-mail subscription, no feedback, no login or sign-up.
  You may type into the search field and use filters, because they only change the view.
- Never buy, donate or pay anything, and never open a payment page.
- Never send a message, e-mail, share or calendar invite. Do not tap "Teilen" or
  "In Kalender" (they hand data to other apps).
- Never delete anything. "Merken" / "Gemerkt" (saving dates on this phone only) is allowed
  and may be undone.
- Never allow or switch on push notifications or reminders; if the browser asks, refuse.
  Refuse the location request too, unless your persona's goal needs it.
- Do not tap "Weg zeigen" (it opens an outside map service).
- A blocked step because of these limits is not a finding.

## What to check
The site is GemeindeRadar, a German events calendar for church communities. Visitors
need no account. Main parts: start page, "Gottesdienste", "Termine" (list, calendar, map),
"Gemerkt", "Mehr" (settings, legal pages).
1. First visit: the welcome / onboarding until the start page. "Nicht jetzt" must work too.
2. The persona's goal (personas.json, `goal`): read the main pages fully, including
   Impressum, Datenschutz and Barrierefreiheit, and check that nothing moves on its own
   (reduced motion is on: no auto-scroll, no carousels, no animated jumps).
3. Find next Sunday's services and open one event; read its details.
4. Termine > Karte: tap a pin and a number circle, read the place card under the map.
5. Layout on THIS device: cut text, overlaps, things hidden behind the bottom navigation.
6. Language and wording: anything unclear or not German for a German reader.
7. Accessibility: when `screen.py` ends with an `accessibility check` line, look at those
   controls on the screenshot. Report each kind once: minor, unless it stops a task.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Sign-up", "screens": ["05", "06"]}]}`
