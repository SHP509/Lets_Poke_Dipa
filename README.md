# lets poke dipa

A self-contained, mobile-first birthday website for Dipa Saha.

## How to host on GitHub Pages

GitHub repository names and URLs cannot contain spaces, so use a repo name like:

`lets-poke-dipa`

Then:

1. Create a new GitHub repository named `lets-poke-dipa`.
2. Upload `index.html` to the root of the repository.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select your `main` branch and `/root`, then save.
6. Your site will usually be available at:

`https://YOUR-GITHUB-USERNAME.github.io/lets-poke-dipa/`

The browser tab title and site label are set to `lets poke dipa`.

## Notes

- No external images, fonts, or audio files are required.
- The birthday song is generated with the browser's Web Audio API.
- Browsers block audio before user interaction, so the song starts at the final screen after she has already tapped/played.
- The photo upload accepts `image/*`; actual format support depends on the browser. JPG, PNG, GIF, and WebP are widely supported.
