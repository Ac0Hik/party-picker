# Party picker: app specification

A single-page party toolkit for phones. It runs entirely in the browser with no backend, no accounts and no network calls, and it is meant to be hosted on GitHub Pages and installed to the home screen as a web app.

## 1. Overview

| Item | Value |
|---|---|
| Type | Static web app (one HTML file plus web app files) |
| Platforms | iPhone/iPad (Safari, iOS 16.4+), Android (Chrome), desktop browsers for testing |
| Dependencies | None. System fonts only; no libraries or CDNs |
| Network | None after first load (offline once the service worker is added, section 6) |
| Storage | `localStorage`, one key: `pp-state` |
| Randomness | `crypto.getRandomValues` (not `Math.random`) |

## 2. Repository layout

```
/
├── index.html              # the app (downloaded from the artifact)
├── manifest.webmanifest    # web app manifest        (to add, section 6)
├── sw.js                   # offline service worker  (to add, section 6)
├── icons/
│   ├── icon-180.png        # apple-touch-icon        (to add)
│   ├── icon-192.png        # Android                 (to add)
│   ├── icon-512.png        # Android, splash         (to add)
│   └── icon-maskable-512.png
├── README.md
└── SPEC.md                 # this file
```

All paths must be **relative** (`./sw.js`, not `/sw.js`), because GitHub Pages serves a project repo from `https://<user>.github.io/<repo>/`.

## 3. Layout and navigation

- Full-height, single-screen layout: header (title + context hint), content area, bottom tab bar.
- `html, body { height: 100% }` and `overflow: hidden` on body. Each view scrolls internally.
- Respects safe areas via `env(safe-area-inset-*)`. The viewport meta must include `viewport-fit=cover`.
- Bottom tab bar, five tabs, each with an SVG line icon and label: **Chooser, Coin, Wheel, Numbers, Games**.
- The last open tab is restored on launch.
- A small footer under the tab bar reads "Developed by ac0hik and Claude · v<version>". The version must match `VERSION` in `sw.js`.
- Header hint text per tab:

| Tab | Hint |
|---|---|
| Chooser | Put fingers on the screen |
| Coin | Heads or tails |
| Wheel | Spin for a name |
| Numbers | Numbers and dice |
| Games | Pick a game |

## 4. Features

### 4.1 Chooser (multi-touch finger picker)

The whole tab is a touch surface (`touch-action: none`, no text selection, no long-press menu).

**Controls (top bar):**
- Mode segmented control: **Pick / Teams / Order**.
- Count selector:
  - Pick: 1 to 9 people
  - Teams: 2 to 8 teams
  - Order: selector hidden
- **Clear** button: removes all circles and results, cancels any countdown and returns to idle.

**Behavior:**
1. Each `pointerdown` adds a colored circle under the finger. Circles follow `pointermove`.
2. There is **no software limit on fingers**. The device's touchscreen sets the limit (typically about 10 on phones).
3. Colors: each finger gets a unique hue, `hsl((211 + i × 137.508) mod 360, 78%, 52%)` (golden-angle spacing), so colors never run out.
4. Circle size shrinks as fingers are added: `max(54px, min(104px, shortSide / 3.6, 104 − max(0, n − 4) × 5))`.
5. Minimum fingers needed before a round can start:
   - Pick: N + 1
   - Teams: N
   - Order: 2
6. Once the minimum is reached, circles pulse and a **2.2 s** countdown starts. Adding or lifting any finger restarts the countdown.
7. Result when the countdown ends:
   - **Pick:** N random circles scale up (×1.4, glow ring). The rest fade to 12% opacity.
   - **Teams:** fingers are shuffled and assigned round-robin to N teams. Each circle shows its team letter (A, B, C…) in a team color: `#0a84ff #ff9f0a #30d158 #ff375f #bf5af2 #64d2ff #ffd60a #ac8e68`.
   - **Order:** each circle shows its random position (1, 2, 3…).
8. Feedback on result: vibration pattern `[60, 40, 120]` (Android only) and a short tone.
9. After a result, the screen resets 2.5 s after all fingers lift, or immediately on Clear or a new touch once all fingers are up.
10. Bottom status line: "N fingers · need X" / "N fingers · hold still" / the result summary.
11. Desktop testing: a mouse click adds a persistent dot, and clicking a dot removes it.
12. Changing mode clears the screen.

### 4.2 Coin

- 3D coin flip (`rotateY`, 1.6 s ease-out, 5 full turns plus the result face). Heads is the blue face with "H". Tails is the dark face with "T".
- Tap the coin or the **Flip** button. Input is ignored while a flip is running.
- The result shows as "Heads" or "Tails".
- Running tally of heads and tails, saved between sessions. **Reset count** sets both to 0.

### 4.3 Wheel (names)

- Canvas wheel, sized to its container and drawn at device pixel ratio.
- Names come from a textarea, one per line. Blank lines are ignored.
- Segment colors cycle through four tints (`--w1` to `--w4`), and the last segment never matches the first. Names are drawn along the radius and truncated with "…" if too long.
- Fixed pointer at the top.
- **Spin** (button or tap the wheel): 5 to 7 full turns plus a random offset, 4.6 s ease-out (quartic). A light vibration tick on each segment change.
- At least 2 names are required. Otherwise it shows "Add at least 2 names".
- The winner is shown in large text below the wheel.
- **Remove the winner after each spin** (checkbox): the winner is removed 1.2 s after the result. **Undo remove** restores the last removed name to its position.
- **Shuffle** randomizes the order of the names.
- The wheel redraws when the theme changes (light or dark).
- Default names: Alex, Sam, Jordan, Priya, Leo, Maya.

### 4.4 Numbers and dice

**Number generator**
- Inputs: From (default 1), To (default 100), How many (1 to 50, default 1).
- If From is greater than To, the values are swapped.
- **No repeats** checkbox (default on). If more numbers are requested than the range holds, the count is capped at the range size.
- With more than 3 results, the numbers are shown as smaller chips.
- History of the last 4 earlier results.

**Dice**
- 1 to 6 dice (default 2), drawn as SVG faces with pips.
- **Roll** button or tap the dice. Shows the total when there are 2 or more dice.

### 4.5 Games

A segmented selector with five games. Card games draw from a shuffled deck with no repeats until the deck runs out, then reshuffle.

| Game | Behavior | Cards |
|---|---|---|
| Truth or dare | Two buttons, Truth and Dare, each draws from its own deck | 15 truths, 15 dares |
| Would you rather | Next card button | 15 |
| Never have I ever | Next card button | 15 |
| Most likely to | Next card button, with the note "Count to three, then everyone points." | 15 |
| Spin the bottle | Tap the bottle or button: rotates 1080° to 2880° (3.2 s ease-out), and the cap points at the chosen person | — |

Content is kept party-friendly (no explicit or drinking prompts). Card text lives in the `G` object in the script and can be edited there.

## 5. Visual design

Clean, minimal, iOS-style. Follows the system light or dark setting.

| Token | Light | Dark |
|---|---|---|
| `--bg` | `#f5f5f7` | `#000000` |
| `--card` | `#ffffff` | `#1c1c1e` |
| `--ink` | `#1d1d1f` | `#f5f5f7` |
| `--mute` | `#6e6e73` | `#98989d` |
| `--line` | `#e5e5ea` | `#2c2c2e` |
| `--fill` | `#ececf0` | `#2c2c2e` |
| `--acc` | `#0a84ff` | `#0a84ff` |

- Font: system stack (`-apple-system, BlinkMacSystemFont, "SF Pro Text", "Segoe UI", Inter, Roboto, system-ui, sans-serif`).
- Title 34px/700. Body 16px. Labels 14px.
- Buttons are 48px tall with a 12px radius. Primary buttons are an accent fill with white text. Secondary buttons are a card fill with a 1px line border.
- Tap targets are at least 44px. There is a visible focus ring (3px accent).
- `prefers-reduced-motion` turns off animations and shortens the spins.

## 6. Making it installable (web app)

These additions are **required** for the "Add to Home Screen" experience and are **not** in the artifact download yet.

### 6.1 Add to `<head>` of `index.html`

```html
<link rel="manifest" href="./manifest.webmanifest">
<link rel="apple-touch-icon" href="./icons/icon-180.png">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="default">
<meta name="apple-mobile-web-app-title" content="Party picker">
<meta name="theme-color" content="#f5f5f7" media="(prefers-color-scheme: light)">
<meta name="theme-color" content="#000000" media="(prefers-color-scheme: dark)">
```

### 6.2 `manifest.webmanifest`

```json
{
  "name": "Party picker",
  "short_name": "Party picker",
  "start_url": "./",
  "scope": "./",
  "display": "standalone",
  "orientation": "portrait",
  "background_color": "#f5f5f7",
  "theme_color": "#0a84ff",
  "icons": [
    { "src": "icons/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "icons/icon-512.png", "sizes": "512x512", "type": "image/png" },
    { "src": "icons/icon-maskable-512.png", "sizes": "512x512", "type": "image/png", "purpose": "maskable" }
  ]
}
```

### 6.3 `sw.js` (offline support)

Cache-first for the app files. Bump `VERSION` on every release so phones pick up the update.

```js
const VERSION = 'pp-v1';
const FILES = ['./', './index.html', './manifest.webmanifest',
  './icons/icon-180.png', './icons/icon-192.png', './icons/icon-512.png'];

self.addEventListener('install', e => {
  e.waitUntil(caches.open(VERSION).then(c => c.addAll(FILES)));
  self.skipWaiting();
});
self.addEventListener('activate', e => {
  e.waitUntil(caches.keys().then(keys =>
    Promise.all(keys.filter(k => k !== VERSION).map(k => caches.delete(k)))));
  self.clients.claim();
});
self.addEventListener('fetch', e => {
  e.respondWith(caches.match(e.request).then(r => r || fetch(e.request)));
});
```

Register it at the end of the `<body>` in `index.html`:

```html
<script>
if ('serviceWorker' in navigator) navigator.serviceWorker.register('./sw.js').catch(() => {});
</script>
```

### 6.4 Icons

- 180×180 (iOS), 192×192 and 512×512 (Android), plus a 512×512 maskable version with the artwork inside the central 80%.
- PNG with no transparency for the iOS icon, because iOS fills transparent areas with black.

## 7. Deployment (GitHub Pages)

1. Push the files in section 2 to the repo's default branch.
2. In the repo, go to **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, then pick the branch and `/ (root)`.
3. The app is served at `https://<user>.github.io/<repo>/`. HTTPS is required for the service worker, and GitHub Pages provides it.
4. **iPhone:** open the URL in Safari, tap Share, then **Add to Home Screen**.
5. **Android:** open the URL in Chrome, open the ⋮ menu, then **Install app** (or **Add to Home screen**).

## 8. Stored data

`localStorage["pp-state"]` holds this JSON:

| Field | Type | Meaning |
|---|---|---|
| `tab` | string | Last open tab: `chooser`, `coin`, `wheel`, `number`, `games` |
| `mode` | string | Chooser mode: `pick`, `teams`, `order` |
| `n` | number | Chooser count for the current mode |
| `names` | string[] | Wheel names |
| `rem` | boolean | Remove the winner after each spin |
| `h`, `t` | number | Coin heads and tails tally |
| `game` | string | Last game: `tod`, `wyr`, `nhie`, `mlt`, `bottle` |

All reads and writes are wrapped in `try/catch`. The app works with defaults if storage is unavailable.

## 9. Known limitations

- **Touch limit:** the number of simultaneous fingers depends on the device's hardware (about 10 on most phones). Software cannot raise it.
- **No vibration on iPhone:** iOS Safari does not support `navigator.vibrate`. Android vibrates.
- **iPad gestures:** four- and five-finger system gestures can interrupt the chooser. Turn them off in the iPad's multitasking and gesture settings if needed.
- **Separate storage on iOS:** a home-screen web app on iOS keeps its own storage, separate from Safari. Names and tallies saved in Safari won't appear in the installed app, and the reverse.
- **Sound:** tones use the Web Audio API and only play after a tap. They are silent when the phone is in silent mode on iOS.
- **Claude-specific code:** `index.html` contains references to `window.claude?.hot`, which preserve state while editing in Claude. They do nothing elsewhere and can be left in or removed.

## 10. Test checklist

- [ ] Chooser: 2, 5 and 10 fingers in each mode. The countdown restarts when a finger is added or lifted.
- [ ] Chooser: Clear works during a countdown and after a result.
- [ ] Chooser: Pick N with fewer than N + 1 fingers doesn't start.
- [ ] Coin: rapid taps don't break the flip. The tally survives a reload.
- [ ] Wheel: spin with 2 and 20 names. Remove the winner, then undo. Long names are truncated.
- [ ] Numbers: From > To, no repeats with a count larger than the range, blank inputs.
- [ ] Dice: 1 to 6 dice, total shown.
- [ ] Games: each deck cycles through every card before repeating.
- [ ] Light and dark mode both readable. The wheel redraws when the mode switches.
- [ ] Installed app opens full screen with no browser bar, works in airplane mode, and safe areas are respected (notch, home bar).
