# Blue Lily

An interactive, cinematic blue water lily (*Nymphaea caerulea*) drawn as a WebGL point cloud under a drifting aurora, with its reflection on the water. The petals unfurl by themselves and a soft piano track loops in the background.

Plain HTML + JavaScript. No build step, no dependencies.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Publish with GitHub Pages

1. Put `index.html`, `assets/` and `README.md` in the root of the repository.
2. **Settings -> Pages -> Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder = `/ (root)`, then *Save*.
3. After a minute the site is live at `https://<your-username>.github.io/<repository-name>/`.

## Controls

- **tap to enter** starts the music and the opening animation (browsers only allow sound after a tap or click).
- **Drag** to tilt and turn the view, all the way to a top-down view. The **Top view** button flips between the normal and the bird's-eye view.
- **Scroll wheel / pinch** to zoom. **Shift-drag or right-drag** (two fingers on touch) to pan.
- **Double-click / double-tap** resets the view. **Space** pauses. **Music** mutes or restores the music.

## Music

"The Way Home (Piano Version)" by Good_B_Music, from Pixabay, re-encoded to 128 kbps MP3. Pixabay music is released under the [Pixabay Content License](https://pixabay.com/service/license-summary/) (free to use in projects, no attribution required, but the audio may not be resold or redistributed as a standalone file). Please check the licence on the track's Pixabay page before publishing.

To use another track, replace `assets/music.mp3` (keep the name, or change the `src` of `<audio id="bgm">` in `index.html`). Without the file the site simply runs silently.
