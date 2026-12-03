# Putting the games on your website

Each game is one HTML file with no server code, no database and no other files, so any web host can serve it.

| Game | File | Live link |
| --- | --- | --- |
| Goo Grid | `index.html` | https://darkstalkermap-prog.github.io/Minigames/ |
| Slime Stack | `slime-stack/index.html` | https://darkstalkermap-prog.github.io/Minigames/slime-stack/ |

The steps below use Goo Grid as the example. For Slime Stack, use its file and link instead.

Pick the option that matches how your website works.

## Option 1: Link to the GitHub Pages copy (no upload)

This repository is public and has GitHub Pages turned on, so GitHub can host the game for you at:

**https://darkstalkermap-prog.github.io/Minigames/**

If that link doesn't load, turn Pages on in the repository: **Settings → Pages → Build and deployment**, set **Source** to *Deploy from a branch*, choose **main** and **/ (root)**, then **Save**. It goes live within a few minutes, and updates by itself every time `main` changes.

Use that address as a link on your site, or as the `src` in the embed code in Option 3.

## Option 2: Upload the file to your own host

Use this if you can upload files to your site (cPanel, FTP, Netlify, Vercel, a static host, etc.).

1. Make a folder on your site called `goo-grid`.
2. Upload `index.html` into it.
3. The game is now at `https://your-site.com/goo-grid/`. Link to it from any page.

## Option 3: Put the game inside one of your pages

Paste this where you want the game to show. Change the `src` to the address from Option 1 or Option 2.

```html
<div style="position:relative;width:100%;max-width:960px;aspect-ratio:4/3;margin:0 auto;">
  <iframe src="https://darkstalkermap-prog.github.io/Minigames/"
          title="Goo Grid"
          allow="autoplay; fullscreen"
          style="position:absolute;inset:0;width:100%;height:100%;border:0;border-radius:12px;"></iframe>
</div>
```

`embed-example.html` in this repository shows the same code in a full page.

**Site builders:** in Wix use **Embed Code → Embed HTML**, in Squarespace use a **Code** block, and in WordPress use a **Custom HTML** block. Paste the snippet above into it.

## Matching Slime Stack to your site

Slime Stack follows each visitor's light or dark setting on its own. You can also set its look by adding options to the end of its link:

| Option | What it does | Example |
| --- | --- | --- |
| `theme=light` / `theme=dark` | Always light or always dark | `.../slime-stack/?theme=dark` |
| `theme=neon` | The Goo Grid look: charcoal, slime green and safety orange | `.../slime-stack/?theme=neon` |
| `accent=` + a hex color | Your brand color for the slime, buttons and highlights (no `#`) | `.../slime-stack/?accent=ff4d8d` |
| `bg=transparent` | No background, so your page shows through behind the tower | `.../slime-stack/?bg=transparent` |

Combine options with `&`, for example `.../slime-stack/?theme=light&accent=3b82f6`.

Slime Stack suits a portrait-shaped spot on your page. This embed works well on both phones and desktops:

```html
<div style="position:relative;width:100%;max-width:420px;aspect-ratio:9/14;margin:0 auto;">
  <iframe src="https://darkstalkermap-prog.github.io/Minigames/slime-stack/"
          title="Slime Stack"
          allow="autoplay"
          style="position:absolute;inset:0;width:100%;height:100%;border:0;border-radius:16px;"></iframe>
</div>
```

## Good to know (Goo Grid)

- **Players click the game first.** Browsers only send key presses to the part of the page that was clicked last. Clicking **Start Match** handles this.
- **The game pauses** when someone clicks outside it or switches tabs, and shows "Click the game to keep playing". Nobody falls into the slime while their keys aren't reaching the game.
- **Arrow keys won't scroll your page** while the game has focus.
- **It's built for desktop.** It needs a physical keyboard for two players.
- **Sound** starts after the first click, because browsers require that. The mute button (or the M key) turns it off, and the choice is remembered on that browser.

## Good to know (Slime Stack)

- **Works with tap, click, Space, Enter or the down arrow.** It plays on phones as well as desktops.
- **Best height is saved** in each visitor's browser, and a dashed "BEST" line shows it on the tower.
- **It pauses** if the visitor switches tabs or clicks outside it; the next tap resumes without dropping a slab.
- **Mute** with the speaker button or the M key.
