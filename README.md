<p align="center">
  <img src="./docs/header.svg" width="100%" alt="ContactMe. Paper lanterns floating on a lake at night" />
</p>

<p align="center">
  <a href="#preview-locally"><strong>Preview locally</strong></a> &nbsp; · &nbsp;
  <a href="#how-it-moves"><strong>How it moves</strong></a> &nbsp; · &nbsp;
  <a href="https://contactraghav.web.app/"><strong>Current portfolio</strong></a>
</p>

**ContactMe** is an earlier version of my personal links page. I wanted each card to feel like something you could pick up. Move the pointer across my initials and the panel tilts while the stars drift behind it.

The [portfolio I use today](https://contactraghav.web.app/) takes you through my projects by cable car. The instructions below open the original card design in this repository.

<p align="center">
  <img src="./docs/cards.webp" width="100%" alt="My initials and name on a glassy panel, over drifting stars" />
</p>

## Preview locally

From the repository root, start a local server with Python 3.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000/` in a browser with WebGL. Move from the profile panel to a social link to compare the tilt. Click a **Currently** card to see the ripple without opening another site. Stop the server with **Ctrl+C**.

There’s no package install or build step. The page loads Three.js r134 and Vanilla Tilt 1.8.1 from cdnjs and the Outfit typeface from Google Fonts. You’ll need a connection for those resources.

## How it moves

- **Depth.** [script.js](./script.js) draws 3,500 colored points with Three.js. On each frame, the particle field moves a little closer to the pointer’s target rotation. That delay creates the parallax effect.
- **Light.** Vanilla Tilt lets the profile panel turn up to 15° and the smaller cards up to 10°. The profile also catches a brighter highlight. Change `max` and `max-glare` in the two `VanillaTilt.init` calls to adjust the difference.
- **Layout.** [style.css](./style.css) sets the perspective, card colors and responsive grid. With reduced motion enabled, CSS hides the particle canvas and shortens transitions. The JavaScript tilt still initializes.

## Make it yours

Edit the initials, bio, social URLs and matching accessible labels in [index.html](./index.html). Check each destination before publishing since the original handles may have changed. The [src](./src) experiments are separate from the scripts this page loads.

**Missing tilt or stars?** Check the browser console for blocked CDN requests or a WebGL error. The particle scene initializes first, so a failure there can also prevent the tilt handlers from loading.

<p align="center">
  <a href="https://github.com/raghavatgit/sau-cs-core"><img src="./docs/next.svg" width="100%" alt="Next stop: sau-cs-core" /></a>
</p>

[Raghav Goyal](https://github.com/raghavatgit) · [Issues](https://github.com/raghavatgit/ContactMe/issues)
