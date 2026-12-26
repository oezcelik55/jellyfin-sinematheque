# Sinematheque

[Türkçe](README.tr.md)

A custom CSS skin that turns Jellyfin's web client into an old movie theatre. It sits on top of the built-in Purple Haze theme. One CSS file, no plugins, no JavaScript.

!\[Home page](screenshots/home.jpg)

I got tired of my film archive looking like a folder, so I started changing things and didn't really stop.

## What it does

The library name on the home page hangs on a marquee with chasing bulbs. Continue Watching runs on a strip of film, with a reel that turns as you scroll. If you hover a poster, the rest of the room goes dark and gold light leaks out from behind it.

!\[Film page](screenshots/film.jpg)

On a film page the poster is in a lit display case. The sign above it says "tonight" if you haven't seen the film and "encore" if you have. Audio and subtitle settings are printed on a ticket. Mark the film as watched and the stub is torn off, add it to favourites and it gets stamped.

!\[Cast](screenshots/cast.jpg)

Actors sit in front of dressing room mirrors. Chapters are frames on a film strip, and every film page closes with a silent film title card.

|||
|-|-|
|!\[Library](screenshots/library.jpg)|!\[Actor page](screenshots/person.jpg)|
|!\[Search](screenshots/search.jpg)|!\[End card](screenshots/end.jpg)|

The films and people in the screenshots are made up.

## Install

1. In your user settings, go to Display and pick **Purple Haze** as the theme.
2. Open Dashboard > General and find **Custom CSS code**. On some versions it's under Branding.
3. If you already have something in there, save a copy.
4. Paste this as the first line and save:

```css
@import url("https://cdn.jsdelivr.net/gh/oezcelik55/jellyfin-sinematheque@v1.0.0/sinematek.css");
```

5. Reload the page with Ctrl+Shift+R.

You can also paste the whole of `sinematek.css` into the box instead. To remove it, empty the box and save.

## English signs

The signs are in Turkish by default. To change them, put this under the import line:

```css
:root {
    --sn-yazi-izlenmedi: "TONIGHT";
    --sn-yazi-izlendi: "ENCORE";
    --sn-yazi-favori: "FAVOURITE";
    --sn-yazi-ara: "INTERMISSION";
    --sn-yazi-son: "THE END";
}
```

Keep the first two under 16 characters or so, otherwise they won't fit on the sign.

Colours work the same way. The main ones are `--sn-gold`, `--sn-pink`, `--sn-sheet` and `--sn-ink`.

## Good to know

* Written for Jellyfin 12.4. Older versions have different markup, so expect things to break there.
* I use it in Chrome on Windows. It hasn't been tested in Firefox or Safari.
* It works on phone-sized screens, but some of the details are desktop only.
* The admin dashboard doesn't load custom CSS, and there is nothing here for the TV layout.
* If your system is set to reduce motion, the animations are off.
* The font (Sofia Sans Extra Condensed) comes from Google Fonts. If you don't want that request, download the file, delete its first line and paste the rest. It falls back to a font on your computer.

## Credits

Made with Claude, an AI model. It wrote the CSS and came up with many of the details. I set the direction, used it on my own server and decided what stayed and what had to go.

Purple Haze is part of [Jellyfin](https://github.com/jellyfin/jellyfin-web). This project is not affiliated with Jellyfin.

If something looks broken, open an issue with a screenshot and your Jellyfin version.

[MIT](LICENSE)

