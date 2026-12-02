# Box Animations

Live: [abdimannor.github.io/box-animations](https://abdimannor.github.io/box-animations/)

The exercise was to move one box inside another with CSS. This repo keeps that box and builds a motion lab around it: you can write your own keyframes, shape the timing with a bezier curve or a physical spring, race five easings against each other, and leave with the exact CSS (or a link) for what you made.

## What is on the page

Three small studies sit at the top. Each one isolates a single idea.

| Study | Property | What it shows |
|---|---|---|
| Sliding box | `translate` | The box travels `calc(100cqi - var(--box))`. The rail is a size container, so the box stops flush with the right edge at any screen width, and `alternate` brings it back with one keyframe. |
| Pulse timing | `scale`, `rotate`, `opacity` | Two boxes share one `@keyframes` rule. The second starts 0.42 s later, and that delay is all it takes to turn one pulse into a two-beat rhythm. |
| Orbit path | `rotate` | A dashed ring turns, and the box on its edge runs the same keyframes in `reverse`. The parent moves the box round the circle, the child cancels the spin, so the box stays upright. That parent and child pair is the nesting idea the exercise started from. |

Every study has its own timeline slider. Dragging it pauses the study and sets its `currentTime` through the Web Animations API, so you can stop on any frame. A bar above the studies changes speed from 0.5x to 2x by rewriting the duration custom properties, and switches between three themes (Night, Paper, Signal). Further down, the CSS for each study is printed with a Copy button, and the page ends with a short motion checklist.

Below that is the playground:

- Keyframe builder. Stops sit on a 0 to 100% track. Click the track to add one, drag a stop to move it, or use the keys (arrows move, Shift moves 10%, Home and End switch stops, Delete removes). Each stop has translate x and y, rotate, scale and opacity. Eight preset animations load into the builder as a starting point.
- Bezier editor. Drag the two control points, or focus one and nudge it with the arrow keys. Eight presets run from `linear` to `back-in-out`. The y values may go from -0.6 to 1.6, which allows overshoot.
- Spring. Mass, stiffness and damping sliders feed the closed-form solution of a damped spring (under-, critically or over-damped). The script finds the moment the spring stays within 0.1% of rest, samples the curve at 41 points up to that moment and writes it as a CSS `linear()` easing. The spring's own time is stretched to fit the duration you chose, so the sliders change the shape of the motion, not its length. A browser without `linear()` support gets a note and keeps the bezier.
- Race. Five boxes cover the same distance in the same time with `linear`, `ease`, an in-out curve, a back-out curve and whatever easing you have built.
- Live CSS and share link. A panel prints the `animation-*` properties and the `@keyframes` for the current state. Copy link puts every setting in the URL hash, keyframes included, so the link reopens the same animation. Values from the hash are checked before use: 2 to 12 stops, each value inside its range, no two stops at the same offset. A link with broken stops opens the sliding box instead, and other bad values are ignored.

## Motion settings

Motion is on by default, also when the operating system asks for reduced motion. That is a deliberate choice for a page whose subject is motion, and the header has a pause button that turns every animation off and remembers the choice in `localStorage`. With motion off the studies show still frames, the scrubbers are disabled and the playground still updates its CSS.

The page also has a second, temporary Pause button in the control bar. It pauses the studies through `animation-play-state` and, for a study you have scrubbed, through the Web Animations API, since a scrubbed animation no longer listens to `animation-play-state`. It is not saved.

All animations are declared once, in a `motion` cascade layer behind `:root:not([data-motion="off"])`. Without JavaScript the attribute is never set, so the three studies still run and only the tools are dead; a `<noscript>` note says so.

## How it is built

Plain HTML, CSS and ES modules. No framework, no bundler, no build step.

- `style.css`: cascade layers (`reset, tokens, base, layout, components, motion`) and theme tokens.
- `script.js`: speed, theme, the temporary Pause button and the copy buttons.
- `motion.js`: the persistent motion switch.
- `playground.js`: shared state, live CSS panel, preview and share link.
- `builder.js`, `bezier.js`, `spring.js`, `race.js`, `scrub.js`: one tool each.

One weak spot: `script.js` reads and writes the theme in `localStorage` without a `try`, while `motion.js` wraps its access. In a browser that blocks storage the theme switch can throw.

## Running it

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`. ES modules do not load from `file://`, so a server is needed.

The tests need Node:

```sh
npm ci
npx playwright install chromium firefox webkit
npm run validate
npm test
```

`npm run validate` runs html-validate. `npm test` runs Playwright in Chromium, Firefox and WebKit. It checks that the page loads without console errors or failed requests, that axe-core finds no accessibility violations, and that motion runs by default under reduced motion, stops with the header button and stays off after a reload. GitHub Actions runs the same steps on every pull request and every push to `master`, and every push to `master` deploys the repository root to GitHub Pages.

## License

MIT. See [LICENSE](LICENSE).
