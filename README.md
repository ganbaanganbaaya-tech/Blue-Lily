# Blue Lily

An interactive, cinematic blue water lily (*Nymphaea caerulea*) drawn as a WebGL point cloud under a drifting aurora, with its reflection on the water. Petals unfurl by themselves, and a piano track loops in the background.

Plain HTML + JavaScript. No build step, no dependencies.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Publish on GitHub Pages

1. Create a repository and upload everything in this folder (keep `assets/` next to `index.html`).
2. Repository **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder = `/ (root)`.
3. After a minute the site is live at `https://<your-username>.github.io/<repository-name>/`.

## Controls

- **tap to enter** starts the music and the opening animation (browsers only allow sound after a tap or click).
- Move the mouse (or drag a finger) for a slight parallax.
- **Space** pauses the animation. The **Music** button mutes or restores the music.

## Change the music

Replace `assets/music.mp3` with another MP3 (same file name), or edit the `src` of the `<audio id="bgm">` tag in `index.html`.

## Music licence

`assets/music.mp3` is a recording of *Merry Christmas Mr. Lawrence* by Ryuichi Sakamoto and is **not** covered by any licence in this repository. It is included for private use only. Remove it, or replace it with music you have the rights to, before making the repository public.
