# Amy Yong · Sky Garden

A 3D portfolio: a little flying deer drifts through a painted sunset sky. Each glowing light is a section of the portfolio (Hello, About, Experience, Projects, Skills, Contact).

Built with plain HTML, CSS and JavaScript plus [three.js](https://threejs.org/) r128, loaded from a CDN. There's no build step.

## Run it in VS Code

The page loads its 3D model and sky image with `fetch`, so it has to be **served over http**. Double-clicking `index.html` (a `file://` address) won't work.

**Option A: Live Server extension (easiest)**
1. Install the "Live Server" extension (by Ritwick Dey).
2. Open this folder in VS Code.
3. Right-click `index.html` and choose **Open with Live Server**.

**Option B: terminal**
```bash
npx serve .
# or
python3 -m http.server 8000
```
Then open http://localhost:3000 (serve) or http://localhost:8000 (python).

You need an internet connection the first time, because three.js and the fonts load from CDNs.

## Files

```
index.html            the whole site: styles, markup, and the 3D scene script
assets/backdrop.jpg   painted sky (islands removed), wrapped around the scene
assets/deer.glb       the flying deer model the page loads (cute chibi flying deer)
assets/deer.json      the previous deer model, as glTF JSON (not used by the page)
assets/deer-original.glb  the first .glb model you supplied (not used by the page)
```

To swap the deer model, replace `assets/deer.glb` or change `load('assets/deer.glb'` in `index.html`. The animation looks for parts named `Wing_Left`, `Wing_Right`, `FrontLeftLeg`/`FrontLeftHoof` (and the other three legs), so a new model needs those names for its wings and legs to move.

## Where to change things in `index.html`

Search for these names:

| What | Search for |
|---|---|
| Section text (About, Experience, Projects, Skills, Contact) | `const pages={` |
| Which sections exist, their labels, tab names and positions in the sky | `const S=[` |
| Name in the top-left | `Amy Yong <i>` |
| Colours and fonts | `:root{` near the top |
| Panel styles (left side on desktop, bottom sheet on phones) | `.card{` |
| Flight pad | `.ctl{` and `.pad{` (styles), `// flight controls` (logic) |
| Controls tips pill (text, close ×, reopen ?) | `class="tips"` (markup and script) and `.tips{` (styles) |
| Deer size | `4.2/Math.max(sz.x` (bigger number = bigger deer) |
| Deer lighting | `HemisphereLight('#fff4f8'` |
| Wing flapping and gliding | `wingFl` |
| Wing poses and beat speed (hover flutter, flight flaps, glide, fold) | `wingHv` and `// pegasus-style wings` |
| Wing looseness (spring stiffness 1100, damping 26) and tip bend (`wsS.v[0]*.08`) | `// the wings follow` and `function bendWing` |
| Leg sweep when flying | `legSweep` |
| Free-flight speed, turning and climbing | `else if(roam){` |
| Camera shots during a section-to-section flight | `const SHOTS=` |
| Cloud sea density and colours | `addPuff(` and `const tint=` |
| Landing on clouds: standing height, cloud surface, landable area | `const FLOOR=` and `const onCloud=` |
| Folded wing pose when standing on a cloud | `const FOLD=` |
| Running speed on a cloud | `top=gd?20:26` |
| Walk-to-run switch speeds (8 → 14) | `rn=landA*` |
| Gallop leg timing | `go:[` |
| Sky colours behind the painting | `const sky=new T.Mesh` |

Each section in `const S=[...]` has `p:[x, y, z]`, its position in the sky. Its `id` must match a key in `pages`.

## Controls

- **Flight pad** (bottom-right): while you hold it the camera stays right behind the deer, so you see it from the back and look where it's heading. Up flies forward, left and right turn, down brakes.
- **Climb / dive buttons** (beside the pad): hold to climb or descend.
- **Landing on clouds**: dive (Shift or the ▼ button) all the way down and the deer lands on the cloud sea, folds its wings and stands in a little cushion of fluff. Push the pad a little to walk, all the way to run (W A S D always runs); climb (Space or ▲) to take off again.
- **Keyboard**: W A S D to fly, Space and Shift to climb and dive, ← → to jump between sections, Esc to close the panel.
- **Drag the sky** (mouse or one finger): look around. Two fingers or right-drag work too.
- **Scroll or pinch**: zoom.
- **Tap a light or a tab**: fly there with the cinematic camera.
- **Tips**: the controls tips pill can be closed with ×; the round **?** button brings it back. The choice is remembered on that device.

## Deploying

It's a static site, so any static host works: GitHub Pages, Netlify, Vercel or Cloudflare Pages. Upload the folder as it is, with `index.html` at the root.

## Notes

- The sky painting came from a screenshot you provided. If you didn't make it yourself, check you're allowed to use it publicly before deploying. A larger original would also look sharper.
- `prefers-reduced-motion` is respected: flights become instant jumps and idle motion stops.
