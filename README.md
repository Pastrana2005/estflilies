# estflilies, coded

A generative-art landing page. Click the button and a curtain of golden and pink
fireworks sets off a garden of lilies that grows from particles and fine hairy
lines, then flies together into a hand-tied bouquet with a pink bow and a
firework finale. Drag to rotate. There is a mute button for the synthesized
sound.

**Live:** https://pastrana2005.github.io/estflilies/

## Running it locally

It is one self-contained `index.html`. Open it in a browser, or serve the folder:

```
python3 -m http.server 8000
```

then visit http://localhost:8000

Rendering uses [three.js](https://threejs.org) r128, loaded from a CDN at
runtime, so the page needs an internet connection the first time.
