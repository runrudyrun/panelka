# Panelka

A nine-storey apartment block wakes up and walks to the sea.

[Play the demo](https://panelka-more-92v.roman-ianvarev.chatgpt.site/)

Hold Space to aim a step, release to plant your foot. Use the left and right arrow keys to balance.

## Run locally

From the repository root, run

```sh
python3 -m http.server 8000 --directory dist
```

Open http://localhost:8000/ in a browser. Audio starts after player interaction. Use http://localhost:8000/?ending=1 to preview the ending.

The game and its procedural sound effects live in `dist/index.html`. The four FLAC files are synchronized soundtrack layers. Serve the entire `dist` directory together. No build step is required.
