# C.A.G.E.D. — Omarchy theme

Remember that short and sweet Half-Life 1 mod exclusively featuring combat
against the marines? Sadly the prison's automated audio system couldn't
jack into Hypr — oh well. The desktop still woke up in **prison amber**
instead of facility blue: Lazerhawk on the speakers, Hypr borders running a
45° **terminal amber → alarm red** gradient (same dual-accent trick as
Asphalt, HEV, Galuga, CS, Cyber Shadow, Doom 2016, Eternal, KI, Rising, Stanley, SF6, T2D & USFIV). Assignment: CELL E3. Name:
\<UNKNOWN\>. Violation: still pending.

Prison-escape theme for [Omarchy](https://omarchy.org/). Inspired by the look
of *Half-Life: C.A.G.E.D.* — **not affiliated with Future Games Select, Cayle
George, or Valve** (see [Credits](#credits--legal-ish) below).

No Omarchy / Windows / other-desktop **C.A.G.E.D.** pack turned up. Closest
Half-Life desktop hits are generic HL themes (Internet Archive Win9x packs,
DeviantArt HL2 Rainmeter) — wrong game, logo-heavy, not port-worthy. Built
from Steam store / library art and HUD-less in-mod screenshots the same way
as the rest of the series (see [More themes like this](#more-themes-like-this)).

Adjacent, different wing of the same building:
[HEV Suit](https://github.com/AlxWolfenstein97/omarchy-hev-suit-theme) is
Black Mesa hazard-orange + blueprint cyan. This pack is the *prison* —
amber CRT glow, rust concrete, Judgment-Bot red. Same universe, different
sentence.

<p align="center">
  <img src="logo.png" alt="Half-Life: C.A.G.E.D. wordmark used for README / branding" width="520" />
</p>

![Desktop preview](preview.png)

## Install

It's in Omarchy's [theme gallery](https://omarchy.org/themes/). Open the Omarchy menu, pick **Install > Style >
Theme** and paste this address:

```
https://github.com/AlxWolfenstein97/omarchy-half-life-caged-theme
```

Or paste this into a terminal:

```bash
omarchy theme install https://github.com/AlxWolfenstein97/omarchy-half-life-caged-theme.git
```

Either way the theme is switched on straight away. Don't run
`omarchy theme set` after it: a second switch skips the first wallpaper.

Coming back to it later? Pick **C.A.G.E.D.** in **Appearance > Theme**.

## Wallpapers

10 wallpapers come with the theme. Flip through them with
**Appearance > Background**, or `omarchy theme bg next`.

| # | Wallpaper |
|---|---|
| 0 | The holding cell |
| 1 | A flooded corridor |
| 2 | The global control room |
| 3 | The sewage pump |
| 4 | Cell blocks D and E, with guards |
| 5 | D block, looking north |
| 6 | The room with the thermonuclear notice |
| 7 | The north dock and the prison van |
| 8 | The Judgment-Bot |
| logo | `omarchy-styled.webp`: the OMARCHY wordmark on an old amber monitor |
| last | `omarchy.webp`: the OMARCHY wordmark in the theme's accent |

Each wallpaper but the last starts with a short intro clip: an old monitor
switches on, a thin line first, then the whole picture. The first one also has
a calm loop, where the picture stays still and its lights slowly breathe.
I'm mostly blind, so they look cool to me, but a well-sighted person might
fairly call them trash. If that's you: swap in your own, or turn intros off
with `omarchy theme bg intro disable`.

**The last wall** is the same OMARCHY wordmark wall Omarchy's own stock themes
ship as `omarchy.webp` (Catppuccin's, for example): Omarchy's `logo.svg` in
`accent`, centered on `background`, at the same size and position. It's here
for anyone who'd rather have plain colors that match the theme. When you
switch to it, a glance of light crosses the letters once, like on Omarchy's
About screen. After that it stays completely still.

## There's more

Everything above is Omarchy's own way of applying a theme. These extras go further, and each is optional.

<details>
<summary><strong>Make the rest of the desktop match</strong> (my plugins, for every theme)</summary>

The theme already colors everything Omarchy themes. These plugins of mine
carry the same colors further, and they work with every theme, not just this
one. They're optional and don't need each other, though a few do more
together (OmaSteam and OmaChat with OmaWeb): pick what you want.

| Plugin | What it themes |
|--------|----------------|
| **[Chroma](https://github.com/AlxWolfenstein97/chroma)** | GTK apps: Papers, GNOME Disks, BleachBit, LibreOffice's toolbars |
| **[OmaOffice](https://github.com/AlxWolfenstein97/omaoffice)** | LibreOffice's page: paper, text, links and marks |
| **[OmaWeb](https://github.com/AlxWolfenstein97/omaweb)** | Websites, in Google Chrome, Chromium, Brave and Edge |
| **[OmaSteam](https://github.com/AlxWolfenstein97/omasteam)** | Steam, and with OmaWeb its store and community pages (install Steam first) |
| **[OmaChat](https://github.com/AlxWolfenstein97/omachat)** | Discord: Vesktop and other clients, and with OmaWeb the web app |
| **[OmaCursor](https://github.com/AlxWolfenstein97/omacursor)** | The mouse pointer |
| **[OmaOBS](https://github.com/AlxWolfenstein97/omaobs)** | OBS Studio (install OBS first) |
| **[OmaHud](https://github.com/AlxWolfenstein97/omahud)** | MangoHud's in-game overlay (install Gaming Tools first) |
| **[OmaVT](https://github.com/AlxWolfenstein97/omavt)** | The text console |
| **[OmaBoot](https://github.com/AlxWolfenstein97/omaboot)** | The Limine boot menu (Limine machines only) |

[OmaMenu](https://github.com/AlxWolfenstein97/omamenu) isn't about colors: it makes long names in the menu
scroll so you can read them.

**All of them at once.** Leave out any line you don't want. `--yes` skips the
questions, and your password may be asked once:

```bash
omarchy plugin add https://github.com/AlxWolfenstein97/chroma.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omaoffice.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omacursor.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omaobs.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omahud.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omavt.git --enable --yes
# Limine machines only: older installs, BIOS machines, Intel Macs and some
# installs alongside Windows (`omarchy boot backend` tells you). A new UEFI
# install usually boots systemd-boot, which has no menu colors to theme:
# omarchy plugin add https://github.com/AlxWolfenstein97/omaboot.git --enable --yes
# Websites:
omarchy plugin add https://github.com/AlxWolfenstein97/omaweb.git --enable --yes
# Steam: install it first from the Omarchy menu (Install > Gaming > Steam),
# then uncomment (OmaSteam's README has the rest):
# omarchy plugin add https://github.com/AlxWolfenstein97/omasteam.git --enable --yes
# Discord: the web app Omarchy ships, or the client you pick in OmaChat's README:
# omarchy plugin add https://github.com/AlxWolfenstein97/omachat.git --enable --yes
# Open GTK4 windows repaint live: SaneAspect's gtk4-live-css, built here
# for your channel's gtk4 and rebuilt by updates (a few minutes; Chroma's README):
# ~/.config/omarchy/plugins/io.github.alxwolfenstein97.chroma/bin/chroma-gtk4-live on
# Last: set up everything added above in one go. Add --with-root and GTK apps
# run as root follow the theme too (the trade is in Chroma's README):
~/.config/omarchy/plugins/io.github.alxwolfenstein97.chroma/tools/arm-all-family.sh
```

**All of them gone again**, with only the packages they installed removed:

```bash
~/.config/omarchy/plugins/io.github.alxwolfenstein97.chroma/tools/wipe-all-family.sh
```

Each plugin's README covers installing and removing it on its own.

Browse more on the [Omarchy plugin marketplace](https://plugins.omarchy.org/),
or see [just mine](https://plugins.omarchy.org/?author=AlxWolfenstein97#catalog), hearts and all.
OmaOffice, OmaSteam and OmaChat aren't on there, only on GitHub; the links above
go straight to them.

</details>

<details>
<summary><strong>This theme's About and screensaver art</strong></summary>

Omarchy's About screen and screensaver can show this theme's own text art. To
use it, paste:

```bash
cp ~/.config/omarchy/themes/half-life-caged/about.txt ~/.config/omarchy/branding/about.txt
cp ~/.config/omarchy/themes/half-life-caged/screensaver.txt ~/.config/omarchy/branding/screensaver.txt
```

Skip this if you already have your own art in `~/.config/omarchy/branding/`,
or back it up first: that folder is really meant for *your* marks, and
there's no need to bring mine. Run the two lines again whenever you come back
to this theme. You can also change the text by hand in **Appearance >
Branding > About** (or **Screensaver**) **> Edit Text**.

The `logo.png` and `icon.png` files are the same marks as pictures, for this
page and for **Set From Image**. In my experience Omarchy's picture-to-text
step is a bit finicky with color and boxes, so the text files are the good
path.

</details>

## Taste

Colors and contrast are tuned for what I like to look at. If they feel loud or
wrong for you, fork and retune `colors.toml` without guilt.

## Good to know

- **The decryption and login screens are Omarchy's own**: the Omarchy logo in
  your theme's colors. If an old picture of mine still shows up there, update
  Omarchy itself and it goes away.

## More themes like this

[Asphalt Legends](https://github.com/AlxWolfenstein97/omarchy-asphalt-legends-theme), [Counter-Strike](https://github.com/AlxWolfenstein97/omarchy-counter-strike-theme), [Cyber Shadow](https://github.com/AlxWolfenstein97/omarchy-cyber-shadow-theme), [Doom 2016](https://github.com/AlxWolfenstein97/omarchy-doom-2016-theme), [Doom Eternal](https://github.com/AlxWolfenstein97/omarchy-doom-eternal-theme), [HEV Suit](https://github.com/AlxWolfenstein97/omarchy-hev-suit-theme), [Killer Instinct](https://github.com/AlxWolfenstein97/omarchy-killer-instinct-theme), [Metal Gear Rising](https://github.com/AlxWolfenstein97/omarchy-metal-gear-rising-theme), [Operation Galuga](https://github.com/AlxWolfenstein97/omarchy-operation-galuga-theme), [The Stanley Parable: Ultra Deluxe](https://github.com/AlxWolfenstein97/omarchy-stanley-parable-theme), [Street Fighter 6](https://github.com/AlxWolfenstein97/omarchy-street-fighter-6-theme), [Terminator 2D: NO FATE](https://github.com/AlxWolfenstein97/omarchy-terminator-2d-no-fate-theme), [Ultra Street Fighter IV](https://github.com/AlxWolfenstein97/omarchy-ultra-street-fighter-iv-theme).

Not from a game: [Noctalia](https://github.com/AlxWolfenstein97/omarchy-noctalia-theme) brings over the
palette of the Noctalia shell, where the itch to theme everything started.

<details>
<summary><strong>How it's made</strong> (for theme reviewers and the curious)</summary>

### What's in the pack

| File | What it's for |
|------|---------------|
| `colors.toml` | The palette: the theme itself |
| `keyboard.rgb` | Keyboard backlight color |
| `backgrounds/` | Wallpapers |
| `backgrounds/intros/` | One intro clip per wallpaper, named after it |
| `backgrounds/loops/` | The looping clip for the first wallpaper |
| `preview.png` | The picture in Omarchy's theme picker |
| `icon.txt` / `logo.txt`, `about.txt` / `screensaver.txt` | About and screensaver text art |
| `icon.png` / `logo.png` | The same marks as pictures |

The theme is files only: no scripts, hooks or anything that runs. Omarchy
generates every app's colors from `colors.toml`.

### Installing by hand

`omarchy theme install` clones the repo into
`~/.config/omarchy/themes/half-life-caged` and switches to it. To do the same by hand:

```bash
git clone https://github.com/AlxWolfenstein97/omarchy-half-life-caged-theme.git ~/.config/omarchy/themes/half-life-caged
omarchy theme set "C.A.G.E.D."
```

Intros live in `backgrounds/intros/<wallpaper-stem>.mp4` and play when you
switch to the theme or to that wallpaper. The loop lives in
`backgrounds/loops/<wallpaper-stem>.mp4` and plays after the intro (not on
battery, with animations off, or in a virtual machine).

### Where the colors come from

The main ones are measured on the game's own screenshots, menus and HUD
where there is one:

| Color | Where it's from |
|-------|-----------------|
| `accent`, `orange` `#EDA04A` | The text on the prison's amber terminals (`#DDA159`), a touch brighter |
| `red` `#F2605C` | The Judgment-Bot and alarm signs, softened; the border uses their exact `#E92B28` |
| `cyan` `#66BFCC` | The cell block board (`#418995`), lifted |
| `background` `#1D1711` | From the first version |

The rest is tuned to sit with those and stay readable.

### The clips and wallpapers

No health bars, scores or menus in any wallpaper: that's the rule for this
whole series. Where each one is from is in the
[credits](#credits--legal-ish).

A small script of mine renders the clips. An intro ends on the exact
wallpaper, so nothing jumps when it stops, and a loop starts and ends on it
too. In the loop the picture itself never moves, only light does. The idea of
building the picture out of the dark comes from Omarchy's own Catppuccin clips.

</details>

## Credits / legal-ish

- Visual inspiration and reference art from **Future Games Select** / **Cayle
  George**’s *Half-Life: C.A.G.E.D.* branding and marketing (Steam library
  logo / hero, official key art, HUD-less Steam store screenshots). Soundtrack
  credit to **Garrett “Lazerhawk” Hays**. **Not affiliated with, endorsed by,
  or sponsored by Future Games Select, Cayle George, Valve, or Lazerhawk.**
  Just public pixels arranged into an Omarchy theme — no money, no official
  product.
- Steam store shots used for holding cell, flooded corridor, Global Control,
  sewage pump, Cell Block D/E, D Block North, thermonuclear countermeasures,
  north dock, and Judgment-Bot 9000 were checked for HUD and title overlays
  before shipping — logo-bearing menu composites / combat HUD frames were
  dropped on purpose.
- If Future Games Select, Cayle George, or Valve hates this existing, they can
  say so and I’ll deal with the repo accordingly.

## License

Do whatever you want with this theme pack unless Future Games Select, Cayle
George, Valve Corporation (or the law) says otherwise. Fork it, recolor it,
ship it in a rice. No warranty — it’s wallpaper and hex codes.
