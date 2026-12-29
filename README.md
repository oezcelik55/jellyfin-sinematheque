# Sinematheque

[Install](#install) · [Tour](#tour) · [Türkçe](README.tr.md)

A custom CSS skin that turns Jellyfin's web client into an old movie theatre. It sits on top of the built-in Purple Haze theme. One CSS file, no plugins, no JavaScript.

![Home page](screenshots/home.jpg)

I got tired of my film archive looking like a folder, so I started changing things and didn't really stop.

## Install

1. In your user settings, go to Display and pick **Purple Haze** as the theme.
2. Open Dashboard > General and find **Custom CSS code**. On some versions it's under Branding.
3. If you already have something in there, save a copy.
4. Paste this as the first line and save:

```css
@import url("https://cdn.jsdelivr.net/gh/oezcelik55/jellyfin-sinematheque@v1.1.0/sinematek.css");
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
    --sn-yazi-sinema: "YOUR CINEMA";
}
```

The last one is the name on the screensaver. Keep the first two under 16 characters or so, otherwise they won't fit on the sign.

Colours work the same way. The main ones are `--sn-gold`, `--sn-pink`, `--sn-sheet` and `--sn-ink`.

## Screensaver

In your user settings, go to Display and set the screensaver to **Logo Screensaver**. The plain Jellyfin logo is replaced by a curtain that closes when you walk away. Move the mouse and it goes away. The setting is per browser.

## Good to know

- Written for Jellyfin 12.4. Older versions have different markup, so expect things to break there.
- I use it in Chrome on Windows. It hasn't been tested in Firefox or Safari.
- It works on phone-sized screens, but some of the details are desktop only.
- The admin dashboard doesn't load custom CSS, and there is nothing here for the TV layout.
- If your system is set to reduce motion, the animations are off.
- The font (Sofia Sans Extra Condensed) comes from Google Fonts. If you don't want that request, download the file, delete its first line and paste the rest. It falls back to a font on your computer.

## Tour

The films and people in the screenshots are made up.

### Home

The library name on a marquee. The bulbs chase each other.

![The library name on a marquee](screenshots/marquee.gif)

Hover the name and they all come on at once.

![Hover the name and they all come on at once](screenshots/gala.jpg)

Continue Watching is a strip of film. The reel turns as you scroll.

![Continue Watching is a strip of film](screenshots/continue.jpg)

Recently added.

![Recently added](screenshots/latest.jpg)

Pages end with a row of art deco fans.

![Pages end with a row of art deco fans](screenshots/frieze.jpg)

### Library

The poster wall. Watched films get a punched hole.

![The poster wall](screenshots/library.jpg)

Hover a poster: a fuse runs around the edge, then gold light leaks out from behind it.

![Hover a poster: a fuse runs around the edge, then gold light leaks out from behind it](screenshots/gold.gif)

| The letter under the cursor grows. | Menus look like a printed programme. |
|---|---|
| ![The letter under the cursor grows](screenshots/lens.jpg) | ![Menus look like a printed programme](screenshots/sort.jpg) |

Play All is a ticket.

![Play All is a ticket](screenshots/play-all.jpg)

### Film page

The opening. There is a clapperboard on the play button.

![The opening](screenshots/film-top.jpg)

Scroll and the picture is cut into strips.

![Scroll and the picture is cut into strips](screenshots/slices.gif)

Poster in a display case, audio and subtitles on a ticket.

![Poster in a display case, audio and subtitles on a ticket](screenshots/film.jpg)

| Not seen yet: "tonight". | Seen: "encore". |
|---|---|
| ![Not seen yet: "tonight"](screenshots/sign-unwatched.jpg) | ![Seen: "encore"](screenshots/sign-watched.jpg) |

| A favourite gets stamped. | A watched one loses its stub. |
|---|---|
| ![A favourite gets stamped](screenshots/ticket.jpg) | ![A watched one loses its stub](screenshots/ticket-torn.jpg) |

Hover an actor for a spotlight and the mirror bulbs.

![Hover an actor for a spotlight and the mirror bulbs](screenshots/cast.jpg)

The director gets a chair with their name on it.

![The director gets a chair with their name on it](screenshots/crew.jpg)

Velvet rope between sections.

![Velvet rope between sections](screenshots/rope.jpg)

Chapters as frames of film.

![Chapters as frames of film](screenshots/scenes.jpg)

Similar films.

![Similar films](screenshots/similar.jpg)

And the closing card.

![And the closing card](screenshots/end.jpg)

### People, collections, series

An actor page. The bulbs light up one by one when it opens.

![An actor page](screenshots/person.jpg)

| Collection. | Series. |
|---|---|
| ![Collection](screenshots/collection.jpg) | ![Series](screenshots/series.jpg) |

### Player

The timeline is a row of frames, the playhead is a cut line.

![The timeline is a row of frames, the playhead is a cut line](screenshots/player.jpg)

Pause and you get an intermission. The letters show the picture in negative.

![Pause and you get an intermission](screenshots/pause.jpg)

Loading is a film leader countdown.

![Loading is a film leader countdown](screenshots/loading.jpg)

### Everything else

Search. An usher's torch follows the title you point at.

![Search](screenshots/search.jpg)

Search results.

![Search results](screenshots/results.jpg)

Favourites on a light table.

![Favourites on a light table](screenshots/favorites.jpg)

Login, between the curtains.

![Login, between the curtains](screenshots/login.jpg)

| Settings on a lobby letter board. | Film menu. |
|---|---|
| ![Settings on a lobby letter board](screenshots/settings.jpg) | ![Film menu](screenshots/menu.jpg) |

### Screensaver

Leave it alone and the curtain closes.

![Screensaver](screenshots/screensaver.gif)

### Phone

| Home | Library | Film | Scenes |
|---|---|---|---|
| ![Home](screenshots/m-home.jpg) | ![Library](screenshots/m-library.jpg) | ![Film](screenshots/m-film.jpg) | ![Scenes](screenshots/m-scenes.jpg) |

## Credits

Made with Claude, an AI model. It wrote the CSS and came up with many of the details. I set the direction, used it on my own server and decided what stayed and what had to go.

Purple Haze is part of [Jellyfin](https://github.com/jellyfin/jellyfin-web). This project is not affiliated with Jellyfin.

If something looks broken, open an issue with a screenshot and your Jellyfin version.

[MIT](LICENSE)
