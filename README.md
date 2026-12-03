# ram-leela-support
Public support and privacy information for Ram Leela on iPhone and iPad.

## Ad landing pages
- `get/`: the original page (sends iPhones straight to the App Store). Kept as the control for the A/B test.
- `play/`: the persuading page (no automatic jump). Taps on the video, picture, button or badge send a Meta
  Pixel `AppStoreClick` and a `Lead` event, then open the App Store.

**Pixel ID:** `var PIXEL_ID` in `play/index.html`: 1083912041406553 (Events Manager dataset "Ram Leela website"). If it ever
says `PIXEL_ID`, no Pixel loads and taps go straight to the store.

**Video:** `play/assets/gameplay.mp4`, 12 s from the App Store preview (Hanuman first, Ravan last), poster.jpg its first frame (H.264, silent, under 1.5 MB).
If it fails to load, the screenshot shows.

**Campaign token:** each ad can add `?ct=<name>` to the page address; it is passed to Apple's campaign link.
Without it `/play/` uses `fb-play`. Compare in App Store Connect: Analytics → Acquisition → Campaigns.

**Testing:** in Events Manager → the Pixel → Test events, open the `/play/` address shown there (or with the
test code), tap the App Store button, and check `PageView`, `AppStoreClick` and `Lead` arrive. Then open the
page from a real Instagram ad or post on an iPhone, tap the button, and check the App Store opens.

**Countries:** leave the UK out of any campaign pointed at `/play/` (owner, 2026-12-02): the page sets Meta's
ad cookies without asking, which UK law expects to be asked first. `/get/` has no Pixel, so UK ads can keep using it.
