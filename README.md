# Solar explorer

A tour of the solar system, from Mercury to Pluto, made with HTML and CSS only (no JavaScript, no build step).

- Pick a planet in the menu, or click the next planet on the horizon to travel outwards.
- "Read more" opens a panel of facts; "Back" closes it.
- Keyboard: Tab to the menu and use the arrow keys to change planet. Tab again to "Read more", press Space to open the panel and the right arrow key to close it.

## Run it

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The page: menu, planets and fact panels |
| `style.css` | All styling, animation and interaction |
| `textures/` | Planet and Moon surface maps |
| `template.html` | Redirect that keeps the page's old address working |

The Montserrat font, the Io and Europa textures, and the photos in the Earth, Saturn and Pluto panels still load from other sites. Without them the page falls back to a system font, plain-coloured moons and alt text.

## Credits

- Based on a [CodePen by Jamie Coulter](https://codepen.io/jcoulterdesign/pen/ZxXbeP).
- Planet and Moon textures, except Pluto: [Solar System Scope](https://www.solarsystemscope.com/textures/), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), resized and recompressed.
- Pluto map: [NASA / Johns Hopkins University Applied Physics Laboratory / Southwest Research Institute](https://commons.wikimedia.org/wiki/File:Pluto_color_mapmosaic.jpg), public domain, resized.
