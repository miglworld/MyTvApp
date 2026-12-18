# UI/UX review, version 0.13.15

Scope: every screen of the TV app, in default text size and with Large text on.
Method: the app ran in Chromium from `index.html`, using the test fixtures in `e2e/`
(a fake playlist, a fake guide, and a stand-in for the Samsung player). Remote keys
were sent as key codes. Screenshots and the text audit are in the session scratchpad
folder `review/shots/`, which is not part of the repository.
Not measured on the TV itself. The checks are from screenshots and computed styles.

## Findings, most important first

1. **Full screen, channel panel: the two key hints overlap.** The panel's hint
   ("OK play · CH+/CH− page · Back close") is drawn over the player's hint
   ("OK channel list · ▲▼ switch channel …") at the bottom left. Both become hard to
   read. With Large text on, the overlap is worse. Seen in `default_10_channel_panel.png`
   and `large_10_channel_panel.png`.

2. **TV Guide: the red "now" line crosses the programme titles.** The vertical line at
   the current time runs through the start of the "World Report" cells. Seen in
   `default_05_tv_guide.png`.

3. **Report a problem: raw Markdown shows in the preview.** The preview lists
   `**What went wrong?**`, `**From the TV**` and triple backticks as plain characters.
   The text is meant for a GitHub issue, but on the TV it looks broken. Seen in
   `default_07_settings_6.png`. Either render it, or label the box as plain text.

4. **More than one accent colour.** Red marks LIVE, the favourite dot, the Delete button
   and the guide's now-line. Green marks the on/off toggles. The rules ask for one
   accent colour, used sparingly. Decide which colour is the accent, then move the other
   markers to neutral or to the accent. Seen in `default_05`, `default_07_settings_1`
   and `default_07_settings_2`.

5. **Small text for a 10-foot screen.** At 1920 × 1080 the channel numbers and counts
   were 18–19 px, the key hints 18–19 px, and much other readable text 16–21 px (guide
   times, group labels, the playlist address and others). Corrected from the first
   version of this report, which said the rest was 21.6 px or more. It was not.

## Status

Findings 1 to 5 were fixed in 0.13.16 (see `CHANGELOG.md`). All readable text is now at
least 22 px. The logo letters and the star and dot marks keep their smaller size. The
red accent is kept. The switches were white in 0.13.16 and are green again from 0.13.17,
at the owner's request.

## Checked and fine

- Live TV list, side menu and Live TV's own menu: focus is clear (white pill), and no
  text is cut off.
- Favorites: the list and the favourite marker are correct. The empty state (no
  favourites) was not captured.
- Settings: all six sections (Playlists, Playback, Channels, Updates, About, Report)
  render without clipping in both text sizes.
- Add playlist: the field, the hint and Save/Cancel fit, in both text sizes.
- Full screen with channel info and the number entry box: legible in both text sizes.

## Contrast

The text audit flagged two results below 4.5:1: about 1.85:1 for "World Report" and
about 2.3:1 for the playlist address. Both are false positives. Each sits on the white
focus pill, and the audit assumed a black background there, while the text is dark
grey. Real contrast on the pill is high. No other text was flagged. Limit: the audit
takes the nearest opaque background, so semi-transparent panels were judged against
black.

## Not checked

- Empty states: no favourites, no playlists, a playlist that fails to load.
- Error messages and the update notice on the TV.
- Number entry while typing more than one digit.
- Real video, real focus rings and Voice Guide on the TV (the browser has no Samsung player).
- Live captions (WCAG 1.2.4), which the handoff already lists as unsupported.

## Not app issues

- "Couldn't load plugin." text and a white band at the top of full screen appear in the
  browser only. The stand-in for the Samsung player causes both. The app's CSS sets the
  player background to transparent and the video to black. Confirm on the TV, not here.
- "Removed from Favorites" toasts in some captures: the right arrow toggles the favourite
  on the focused channel (shown in the hint "▶ favorite"), so the test's key presses
  caused them.
