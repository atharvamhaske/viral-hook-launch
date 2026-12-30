<p align="center">
  <a href="https://viralhooklaunch.lol"><img src="examples/viralhook-logo.png" width="72" alt="viralhook logo"></a>
</p>

<h1 align="center">viral-hook-launch</h1>

<p align="center">
  An agent skill that turns one website link into a 7 second launch video.
</p>

<p align="center">
  <a href="https://viralhooklaunch.lol"><b>See films made with it</b></a> ·
  <a href="https://viralhooklaunch.lol/submit">Submit yours</a> ·
  <a href="https://viralhooklaunch.lol/pro?utm_source=github&utm_medium=readme&utm_campaign=top">Pro</a> ·
  <a href="https://viralhooklaunch.lol/sponsor">Sponsor</a> ·
  <a href="https://x.com/AtharvaXDevs">@AtharvaXDevs</a>
</p>

<p align="center">
  <a href="https://viralhooklaunch.lol"><img src="examples/viralhook.jpg" alt="The viralhook gallery: a wall of 7 second launch films made with this skill"></a>
</p>

The logo stays dead centre. Thirty scenes cut around it, very fast at first, then slower, until the name lands. The skill reads your name, logo, brand colour, fonts, headline and screenshots from the site.

| [Meadows](https://trymeadows.site) | [gofunc](https://gofunc.xyz) |
| --- | --- |
| ![Meadows launch video, in pink](examples/meadows.gif) | ![gofunc launch video, in blue](examples/gofunc.gif) |
| [Full quality](examples/meadows.mp4) | [Full quality](examples/gofunc.mp4) |

These two were made by hand first. The skill is the same film, rebuilt so it works for any site. Both are silent here because we don't own the sound they were cut to.

## Install

```bash
npx skills add atharvamhaske/viral-hook-launch
```

Or copy `skills/viral-hook-launch` into your agent's skills folder, for example `~/.claude/skills`.

## Use

> make a viral hook launch video for https://your-site.com

The agent reads the brand, writes the words from your own copy, renders the film and checks every scene. You get `out/hook.mp4`: 1920x1080, 60 fps, 7 seconds.

## Need more than 7 seconds?

This skill is free and stays free. [Pro](https://viralhooklaunch.lol/pro?utm_source=github&utm_medium=readme&utm_campaign=section) is five more skills for the rest of a launch: a 30 to 45 second film with sound, teasers, vertical reels, blog covers and a logo kit. One payment, nothing renews.

## Without an agent

Needs Node 22.18 or later. ffmpeg is only for the check sheet.

```bash
cp -R skills/viral-hook-launch/film my-hook && cd my-hook
npm install
npm run brand -- https://your-site.com
# edit the words in src/brand.json
npm run render
npm run sheet
```

## What it reads from the site

- Logo: from the navbar, else the site icon. It is recoloured to stay readable on light, dark and brand colour
- Colour: the strongest one on buttons, links and headings. The film uses only that, black and white, unless you set `palette` in `src/brand.json`
- Type: the headline and body fonts
- Screens: the real site on a phone and a laptop

It can guess wrong on unusual sites. Everything it found is in `src/brand.json`, so you can correct it.

## Good to know

- Sound: the film is silent until you add a file you have the rights to. The two examples were cut to other people's sound, so it is not included.
- Flashing: the first second cuts fast between light and dark, which can harm people sensitive to flashing. Say so when you post it.
- Only make films for products you own or work for. Logos, fonts and screenshots belong to their owners.
- It uses [Remotion](https://www.remotion.dev), which is free for individuals and small companies. Larger companies need [a licence](https://www.remotion.dev/license).

## Credits

The format comes from short launch films on X in December 2026: [Ribbon](https://x.com/abhijitwt/status/2135571391357542490) by abhijitwt, [Inboxjot](https://x.com/imarikchakma/status/2135067064008335592) by imarikchakma and Puffle by manasvitiwarii. The code and every scene here are our own.

The gofunc logo is based on the Go gopher by Renee French. Icons are from [Lucide](https://lucide.dev).

## Licence

MIT for the code. The Meadows and gofunc names, logos and artwork in `examples` are not covered.

## Sponsors

<p>
  <a href="https://gofunc.xyz"><img src="examples/sponsor-gofunc.svg" alt="gofunc.xyz" height="56"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://trymeadows.site"><img src="examples/sponsor-meadows.png" alt="Meadows" height="56"></a>
</p>

[gofunc.xyz](https://gofunc.xyz) and [Meadows](https://trymeadows.site) are Legend sponsors. Sponsors lead the wall on [viralhooklaunch.lol](https://viralhooklaunch.lol) and are listed here. [Take a slot](https://viralhooklaunch.lol/sponsor).

---

<p align="center">
  Made one? Post it on X, then <a href="https://viralhooklaunch.lol/submit">submit it to the wall</a>.<br>
  Made by <a href="https://x.com/AtharvaXDevs">@AtharvaXDevs</a> · MIT
</p>
