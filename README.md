# Blue Lily

An interactive, cinematic blue water lily (*Nymphaea caerulea*) drawn as a WebGL point cloud under a drifting aurora, with its reflection on the water. Petals unfurl by themselves, and a soft instrumental track loops in the background.

Plain HTML + JavaScript. No build step, no dependencies.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Publish on GitHub Pages

1. Upload everything in this folder to a repository (keep `assets/` next to `index.html`).
2. **Settings -> Pages -> Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder = `/ (root)`.
3. After a minute the site is live at `https://<your-username>.github.io/<repository-name>/`.

The music is optional: if `assets/music.m4a` is missing, the site simply runs silently.

## Controls

- **tap to enter** starts the music and the opening animation (browsers only allow sound after a tap or click).
- Move the mouse (or drag a finger) for a slight parallax.
- **Space** pauses the animation. The **Music** button mutes or restores the music.

## Change the music

Replace `assets/music.m4a` with another audio file (keep the name, or edit the `src` of `<audio id="bgm">` in `index.html`). GitHub's web uploader accepts files up to 25 MB.

## Music licence

The bundled track is a 20-minute excerpt of a Studio Ghibli soundtrack compilation. The underlying music and recordings belong to their rights holders and are **not** covered by any licence in this repository. Use it for private sharing only. Before making the repository public, delete `assets/` or replace the file with music you have the rights to (for example royalty-free or CC0 tracks).
