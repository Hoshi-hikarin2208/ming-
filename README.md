# Little Purr World ♡

> A little world of comfort, one purr at a time.

![HTML5](https://img.shields.io/badge/HTML5-F4B5A7?style=for-the-badge&logo=html5&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-B9D8F5?style=for-the-badge&logo=css&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-F8E1A1?style=for-the-badge&logo=javascript&logoColor=black)
![ASCII Art](https://img.shields.io/badge/ASCII_ART-D9C4F2?style=for-the-badge)
![MIT License](https://img.shields.io/badge/LICENSE-MIT-F5BBD5?style=for-the-badge)
![Offline Ready](https://img.shields.io/badge/OFFLINE-READY-BDE4CD?style=for-the-badge)
![Responsive](https://img.shields.io/badge/RESPONSIVE-C6DDF5?style=for-the-badge)
![Made with Love](https://img.shields.io/badge/MADE_WITH_LOVE-F6C7DC?style=for-the-badge)

Little Purr World is a cozy, interactive virtual kitten experience built with procedural colored ASCII/Unicode artwork, gentle animations, original synthesized music, and encouraging messages. Explore dreamy worlds, dress up your kitten, or simply leave it running as a relaxing desktop companion.

![Little Purr World screenshot](preview.png)

## Features

- 32 kitten varieties, 12 animated environments and 16 outfits.
- Full-viewport artwork, optional browser fullscreen and hideable controls.
- Adjustable ASCII detail with high-density rendering options.
- Natural mouse and touch interactions, including headpats, nose boops, paws and tail reactions.
- Interactive decorations, gift opening, sparkles and hearts.
- Idle breathing, blinking, purring, playtime and naps.
- 500 affirmations that appear automatically at random intervals, with adjustable timing.
- Affection counter and a journal for saving favorite affirmations.
- Scene-dependent synthesized instrumental music, purring and interaction sounds, with separate audio controls.
- Responsive layout, no build step, no external runtime dependencies.

## Getting started

### Run locally

1. Download or clone the repository.
2. Open `index.html` in a modern browser.
3. Choose **Customize** to change your kitten, world, outfit or artwork detail.
4. Enable music and purring if desired. Browsers require a user gesture before playing audio.

No installation is required. For a local development server, optionally run the following from the project directory (requires Python 3):

```bash
python -m http.server 8000
```

Open <http://localhost:8000>.

### Deploy online

The application is a static website. Upload `index.html` to any static hosting provider, such as GitHub Pages, Netlify or Vercel. No backend or build command is needed.

For GitHub Pages, push the project to a repository, open **Settings → Pages**, choose **Deploy from a branch**, select your default branch and the root folder, and save. GitHub will provide the published URL when deployment completes.

## How to play

| Interaction | Reaction |
| --- | --- |
| Tap or stroke the kitten's head | Happy headpat animation and hearts |
| Tap the nose | Nose boop |
| Tap the paws or tail | Playful reaction |
| Tap the Christmas tree | Magical lights and sparkles |
| Tap a present | Gift-opening animation |
| Tap the fireplace, lamp or window | Scene-specific effects |
| Tap the rug | Nap reaction |
| Leave the kitten idle | Automatic affirmations and gentle animation |

Decorations are interactive where they are present in the selected world. Treats, playtime, naps and the affirmation journal are also available in the controls.

### Keyboard shortcuts

| Key | Action |
| --- | --- |
| `H` | Hide or show controls |
| `F` | Toggle fullscreen |
| `M` | Toggle music |
| `Space` | Pause or resume artwork |

## Worlds and soundscapes

| World | Musical atmosphere |
| --- | --- |
| Pink Christmas bedroom | Gentle lullaby |
| Snowy Christmas forest | Christmas music box |
| Purple galaxy forest | Dreamy ambient synth |
| Cozy fireplace | Soft piano |
| Aurora snowland | Glass chimes |
| Cherry blossom garden | Gentle waltz |
| Moonlit lake | Peaceful nocturne |
| Rainy café | Mellow jazz-inspired music |
| Starlit cloud kingdom | Dreamy lullaby |
| Lavender meadow | Soft plucked melodies |
| Christmas candy village | Playful music box |
| Cozy book nook | Quiet piano |

Music and purring are generated locally using Web Audio rather than streamed or downloaded recordings.

## Technology

- HTML5 and CSS for the responsive interface.
- Vanilla JavaScript for interaction, animation and procedural scene generation.
- Canvas-based ASCII rendering with optional GPU acceleration and a CPU fallback.
- Web Audio API for synthesized music, purring and sound effects.
- Local storage for supported companion preferences and journal data.

## Project structure

```text
little-purr-world/
├── index.html    # Self-contained application
├── preview.png   # Project screenshot
├── assets/
│   └── badges/   # Local README badges
├── README.md     # Documentation
└── LICENSE       # MIT license
```

## Customization

The application is contained in `index.html`. Edit the HTML and CSS to change the interface, or the JavaScript to customize kitten palettes, scenes, accessories, affirmations, animation timing and sound synthesis. The in-app controls allow many of these choices without editing code.

## Troubleshooting

- **No sound:** enable music or purring after clicking or tapping the page, and check the volume controls.
- **Slow animation:** reduce ASCII detail or use adaptive quality if available.
- **Fullscreen does not activate:** use the fullscreen control after interacting with the page; browser and device support varies.
- **Preferences do not persist:** local storage may be restricted in private browsing or when opening local files. Try a local HTTP server.
- **Blank screen:** use a current browser and check its developer console for errors.

## Privacy and limitations

The application is designed to run locally without an account or backend. Browser storage is used for supported saved data. README badges are stored locally in `assets/badges/` and do not require an external badge service. Audio is synthesized, not a recording of a real kitten. Rendering performance and fullscreen support depend on the browser and device.

## Contributing

Ideas, bug reports and improvements are welcome. When reporting a bug, include your browser, device, selected world, detail setting and steps to reproduce it. Keep new features compatible with the standalone offline experience whenever possible.

## License

This project is offered under the MIT License, subject to the copyright holder adopting the included license. See [LICENSE](LICENSE). Third-party materials, if added later, remain subject to their respective licenses.

---

Made for quiet moments, warm lights and tiny happy purrs. ♡
