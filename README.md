<div align="center">

# ⌃⇥ Tabber

**Zen-style tab switching for Google Chrome on macOS and Windows.**

Hold <kbd>Ctrl</kbd>, tap <kbd>Tab</kbd> (or <kbd>Alt</kbd>+<kbd>Q</kbd> on Windows) to walk back through your tabs in the order you used them, release to jump.

Makes Chrome switch to your **most recently used tab** (MRU), like Zen Browser
and Firefox, instead of the next tab to the right.

[**Download**](https://github.com/diegogontijo/macOS-chrome-tab-switcher/releases/latest) · [**FAQ**](#-faq)

![macOS](https://img.shields.io/badge/macOS-000000?style=flat-square&logo=apple&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D4?style=flat-square&logo=windows&logoColor=white)
![Chrome](https://img.shields.io/badge/Chrome-121%2B-4285F4?style=flat-square&logo=googlechrome&logoColor=white)
![Manifest V3](https://img.shields.io/badge/Manifest-V3-34A853?style=flat-square)

</div>

---

## ✨ Features

- **Most recently used order.** The shortcut goes to the tab you were just on, not the next one to the right.
- **Hold to browse, release to switch.** Just like Zen: the list stays open while the modifier key is held.
- **No flicker on quick taps.** The list only appears after 150 ms, so a quick tap just toggles between your last two tabs.
- **On-screen list** with favicon, title and site, in light and dark mode.
- **Works everywhere.** On pages where Chrome blocks extensions (`chrome://`, Web Store, New Tab), the list opens in a small popup window instead.
- **macOS and Windows.** <kbd>Ctrl</kbd>+<kbd>Tab</kbd> on Mac (with Karabiner-Elements), <kbd>Alt</kbd>+<kbd>Q</kbd> on Windows with nothing else to install.
- **Minimal permissions.** No "read and change all your data on all websites".

## ⌨️ Shortcuts

| Action | macOS | Windows |
|---|---|---|
| Toggle with the last used tab | <kbd>Ctrl</kbd>+<kbd>Tab</kbd> (quick) | <kbd>Alt</kbd>+<kbd>Q</kbd> (quick) |
| Move down the list (older tabs) | Hold <kbd>Ctrl</kbd>, tap <kbd>Tab</kbd> <kbd>Tab</kbd>… | Hold <kbd>Alt</kbd>, tap <kbd>Q</kbd> <kbd>Q</kbd>… |
| Move up the list | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Tab</kbd> | <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>Q</kbd> |
| Go to the highlighted tab | Release <kbd>Ctrl</kbd> | Release <kbd>Alt</kbd> |
| Close the list without switching | <kbd>Ctrl</kbd>+<kbd>Esc</kbd> | — |
| Go straight to a tab | Click it | Click it |

The list shows tabs from the **current window** only, same as Zen.

## 🧠 How it works

### macOS

Chrome doesn't let any extension use <kbd>Ctrl</kbd>+<kbd>Tab</kbd>. So
[Karabiner-Elements](https://karabiner-elements.pqrs.org/) catches it first
(**only while Chrome is in front**) and turns it into internal shortcuts the
extension understands:

```
 you press            karabiner sends        extension command
 ───────────────      ───────────────        ─────────────────
 ctrl+tab        ──▶  ctrl+shift+1      ──▶  mru-next
 ctrl+shift+tab  ──▶  ctrl+shift+2      ──▶  mru-prev
 release ctrl    ──▶  ctrl+shift+3      ──▶  mru-commit
 ctrl+esc        ──▶  ctrl+shift+4      ──▶  mru-cancel
```

### Windows

<kbd>Alt</kbd>+<kbd>Q</kbd> is a regular extension shortcut, so no extra software
is needed. On the first <kbd>Alt</kbd>+<kbd>Q</kbd>, the extension starts watching
the page for <kbd>Alt</kbd> being released, which confirms the switch.

Where the page can't see the key (`chrome://` pages, New Tab, or while typing in
the address bar), the switch is confirmed after a short pause (0.7 s) instead.

### Both

The tab order comes from Chrome itself (`tab.lastAccessed`), so nothing is lost
if the extension's service worker restarts.

## 🚀 Installation

### macOS

#### 1. Install Karabiner-Elements

```bash
brew install --cask karabiner-elements
```

Or download the installer from [karabiner-elements.pqrs.org](https://karabiner-elements.pqrs.org/).

Open Karabiner-Elements and grant what macOS asks for:

- **System Settings → General → Login Items & Extensions**
  - turn on the Karabiner items under *Allow in the Background*
  - click ⓘ next to *Driver Extensions* and enable **Karabiner-VirtualHIDDevice**
- **System Settings → Privacy & Security → Input Monitoring**
  - enable **karabiner_core_service**

Using an external keyboard? Make sure it's checked under **Karabiner → Devices**.

> You don't need to keep the Karabiner window open. Its background services
> keep running and start automatically at login.

#### 2. Enable the rule

```bash
mkdir -p ~/.config/karabiner/assets/complex_modifications
cp karabiner/tabber.json ~/.config/karabiner/assets/complex_modifications/
```

In Karabiner-Elements: **Complex Modifications → Add predefined rule** → **Enable** next to *Tabber*.

#### 3. Load the extension

1. Open `chrome://extensions`
2. Turn on **Developer mode** (top right)
3. Click **Load unpacked** and pick the `extension/` folder

> The extension runs straight from this folder, so don't move or delete it.

#### 4. Check the shortcuts

Open `chrome://extensions/shortcuts` and make sure **Tabber** has all 4:
<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>1</kbd> through <kbd>4</kbd>. If one is
empty (Chrome skips shortcuts that conflict), click the pencil and set it.

### Windows

#### 1. Get the extension

On this repository's page click **Code → Download ZIP** and unzip it, or clone
the repository.

#### 2. Load the extension

1. Open `chrome://extensions`
2. Turn on **Developer mode** (top right)
3. Click **Load unpacked** and pick the `extension` folder

> The extension runs straight from this folder, so keep it somewhere permanent.

#### 3. Check the shortcuts

Open `chrome://extensions/shortcuts` and make sure **Tabber** has
<kbd>Alt</kbd>+<kbd>Q</kbd> on the first command and
<kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>Q</kbd> on the second. If one is empty, click
the pencil and set it.

That's it. No Karabiner or other software on Windows.

## 🧪 Try it

1. Open 5 tabs and visit them in order: A, B, C, D, E
2. Quick <kbd>Ctrl</kbd>+<kbd>Tab</kbd> (<kbd>Alt</kbd>+<kbd>Q</kbd>) → you're on D. Again → back to E
3. Hold <kbd>Ctrl</kbd> (<kbd>Alt</kbd>), tap <kbd>Tab</kbd> (<kbd>Q</kbd>) twice → the list shows C highlighted. Release → you're on C
4. In `chrome://settings` the list opens in a popup window
5. On Mac, in other apps (Terminal, VS Code…) <kbd>Ctrl</kbd>+<kbd>Tab</kbd> works as usual

## 📁 Project structure

```
extension/
├── manifest.json     commands and permissions
├── background.js     tab order, switching, commit / cancel
├── ui.js             tab list component (shared)
├── overlay.js        list drawn on top of the page
├── fallback.html     popup window for protected pages
└── fallback.js
karabiner/
└── tabber.json       karabiner rule (macOS only)
test/
├── background.test.mjs
└── preview.html      visual preview of the list
```

## 🔐 Permissions

| Permission | Why |
|---|---|
| `tabs` | Read tab titles and URLs to build the list |
| `scripting` + `activeTab` | Draw the list on the current tab, granted by the shortcut itself |
| `favicon` | Show site icons |

## 🛠 Development

Run the tests (they mock the Chrome APIs, for both macOS and Windows behavior):

```bash
node --test test/
```

Tweak the list's look without reloading the extension:

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

Then open `http://127.0.0.1:8765/test/preview.html`.

After changing the extension, hit **reload** on its card in `chrome://extensions`.

## ❓ FAQ

### How do I make Ctrl+Tab switch to the last used tab in Google Chrome?

Chrome's <kbd>Ctrl</kbd>+<kbd>Tab</kbd> always goes to the next tab on the right,
and there is no setting to change it. Tabber changes that on macOS: install
Karabiner-Elements, enable the Tabber rule and load the extension
([installation](#-installation)). After that, <kbd>Ctrl</kbd>+<kbd>Tab</kbd> takes
you to the tab you used before, in most recently used order.

### Can I get Zen Browser's (or Firefox's) Ctrl+Tab behavior in Chrome?

Yes, that's exactly what Tabber does. Hold <kbd>Ctrl</kbd>, tap <kbd>Tab</kbd> to
move through your recent tabs in an on-screen list, and release <kbd>Ctrl</kbd> to
switch. It mirrors Firefox's *"Ctrl+Tab cycles through tabs in recently used order"*
option, which Zen Browser uses. On Windows the same behavior uses
<kbd>Alt</kbd>+<kbd>Q</kbd>.

### How do I switch tabs in recently used order in Chrome on Windows?

Load Tabber and use <kbd>Alt</kbd>+<kbd>Q</kbd>: a quick tap toggles your last two
tabs, and holding <kbd>Alt</kbd> while tapping <kbd>Q</kbd> walks further back.
Release <kbd>Alt</kbd> to switch. Nothing else needs to be installed.

### Why can't a Chrome extension use Ctrl+Tab on its own?

Chrome reserves <kbd>Ctrl</kbd>+<kbd>Tab</kbd>: the `chrome.commands` API doesn't
accept the Tab key, and web pages never receive the shortcut. On macOS, Tabber works
around this with Karabiner-Elements, which catches <kbd>Ctrl</kbd>+<kbd>Tab</kbd> at
the system level (only while Chrome is in front) and forwards it to the extension.
On Windows it uses <kbd>Alt</kbd>+<kbd>Q</kbd>, which extensions are allowed to use.

### How do I switch back to the previous tab in Chrome?

With Tabber, a quick <kbd>Ctrl</kbd>+<kbd>Tab</kbd> on Mac (or <kbd>Alt</kbd>+<kbd>Q</kbd>
on Windows) toggles between your two most recent tabs, like <kbd>⌘</kbd>+<kbd>Tab</kbd>
or <kbd>Alt</kbd>+<kbd>Tab</kbd> does for apps.

### Is this the same as Chrome's tab search?

No. Tab search is a searchable list you type into. Tabber is the quick
hold-and-release switcher for jumping between the tabs you just used.

### Does it work on Windows or Linux?

Windows, yes, with <kbd>Alt</kbd>+<kbd>Q</kbd> (see [installation](#windows)).
Linux is not supported yet.

### Does it work in Brave, Edge, Arc or other Chromium browsers?

Not tested. The extension should load in Chromium-based browsers. On Mac, the
Karabiner rule only targets Google Chrome; adding the browser's bundle identifier
to `karabiner/tabber.json` is the starting point.

### Does it collect data or need access to all my websites?

No. It makes no network requests and stores nothing. It only uses `tabs`,
`scripting` + `activeTab` (granted by the shortcut itself) and `favicon`. See
[permissions](#-permissions).

### Do I need to keep Karabiner-Elements open?

No. You can close its window (even with <kbd>⌘</kbd>+<kbd>Q</kbd>). Its background
services keep running and start automatically at login.

## 📝 Notes

### macOS

- Chrome's native <kbd>Ctrl</kbd>+<kbd>Tab</kbd> (next tab) stops working. For
  sequential switching use <kbd>⌘</kbd>+<kbd>⌥</kbd>+<kbd>→</kbd> / <kbd>←</kbd>
  or <kbd>⌘</kbd>+<kbd>⇧</kbd>+<kbd>]</kbd> / <kbd>[</kbd>.
- Every time you release <kbd>Ctrl</kbd> in Chrome, Karabiner sends
  <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>3</kbd>. The extension ignores it when no
  switch is in progress.
- The rule targets stable Chrome (`com.google.Chrome`). For Beta or Canary, add
  `^com\\.google\\.Chrome\\.beta$` / `...canary$` to `bundle_identifiers` in
  `karabiner/tabber.json`.

### Windows

- Chrome's own <kbd>Ctrl</kbd>+<kbd>Tab</kbd> keeps working as usual.
- On `chrome://` pages, New Tab, or with the cursor in the address bar, the switch
  is confirmed after a 0.7 s pause instead of on <kbd>Alt</kbd> release.
- There is no cancel shortcut, because <kbd>Alt</kbd>+<kbd>Esc</kbd> belongs to Windows.

## 🗑 Uninstall

- **Chrome:** remove Tabber in `chrome://extensions`
- **Karabiner (macOS):** disable the rule under Complex Modifications, or uninstall the app
