# Portfolio: build notes

Notes from building my portfolio as a video editor: a single static page with
an interactive replay player and a Premiere-style editor timeline, hosted on Cloudflare Pages. The source is private;
these are the parts worth reusing.

## Stack

- One HTML page, pre-rendered at build time by a small Node script. No framework, no bundler.
- CSS and JS inlined into the page; assets copied with a content hash in their name.
- Hosted on Cloudflare Pages: root `site`, build `npm run build`, output `dist`.

## Build

**Inline everything and let the minifier rename it all.** Every script file is joined and wrapped in one function
before minifying. Nothing is global, so the minifier can mangle every name, not only locals.

```js
import { minify } from "oxc-minify";
const source = `(()=>{\n${files.join("\n")}\n})();`;
const { code } = minify("app.js", source, { mangle: { toplevel: true }, compress: true });
```

**Hashed assets, cached forever.** Each file becomes `name.<sha256 first 8>.ext`; the HTML is always revalidated.
Cloudflare Pages reads this from `dist/_headers`:

```
/assets/*
  Cache-Control: public, max-age=31536000, immutable
/
  Cache-Control: public, max-age=0, must-revalidate
```

**Native npm packages on Cloudflare Pages.** `oxc-minify` and `@minify-html/node` ship a binary per platform as
optional dependencies. A lockfile generated on Windows still lists the Linux ones, so the Pages build works, but
check that `package-lock.json` contains entries like `@minify-html/node-linux-x64` before deploying. Pin Node with
a `.node-version` file.

**`@minify-html/node` is CommonJS.** In an ES module, import it as default: `import minifyHtml from "@minify-html/node"`.

**Two languages without a runtime library.** Portuguese text is written in the HTML; the build looks up its English
version and writes it next to it as `data-en` (or `data-en-title`, `data-en-aria-label`). Switching only swaps
strings, and only the ones that differ.

## Rendering cost

**`content-visibility: auto` for sections below the fold.** The browser skips their layout and paint until they get
close to the screen. Give them a size so the scrollbar doesn't jump:

```css
#works, #cinema, #contact { content-visibility: auto; contain-intrinsic-size: auto 1100px; }
```

Forcing those sections to render early "to warm them up" made loading slower, not faster.

**No `backdrop-filter` on fixed elements.** A blur under a fixed header is recomputed on every scrolled frame.
A solid background that fades in on scroll is free:

```css
header::before { content: ""; position: absolute; inset: 0; z-index: -1; background: #0a0a0c; opacity: 0; transition: opacity .25s; }
header.scrolled::before { opacity: 1; }
```

**No large blurred `text-shadow`.** A glow with a 40 px blur behind a big title is repainted whenever the title
moves. Put the glow in the section background as a `radial-gradient` instead: painted once.

**Animate `transform` and `opacity` only.** Playheads, markers and the custom cursor move with `translate3d`, so they
never trigger layout.

**Ease in one `requestAnimationFrame` loop that stops when it settles,** instead of restarting a CSS transition on
every `mousemove`. Make the easing independent of the refresh rate:

```js
const smoothing = (elapsedMs, timeConstantMs) => 1 - Math.exp(-elapsedMs / timeConstantMs);

const step = now => {
  const amount = smoothing(now - (last || now - 16), 70);
  last = now;
  x += (targetX - x) * amount;
  title.style.transform = `rotateY(${x.toFixed(2)}deg)`;
  if (Math.abs(targetX - x) > .02) frame = requestAnimationFrame(step);
  else frame = last = 0;
};
```

**Watch for a CSS transition on the same property.** If an element has `transition: transform 1s` (for example,
from an entrance animation) and a script writes `transform` every frame, each write restarts the transition and
the element barely moves. Remove the transition once the entrance ends:

```js
title.addEventListener("transitionend", () => title.classList.add("settled"), { once: true });
// CSS: #title.settled { transition: none; }
```

**Set text only when it changes.** A timecode updated every frame still costs style work if the string is the same:

```js
const setText = (el, text) => { if (el.textContent !== text) el.textContent = text; };
```

## Video

**Show the native `<video>`, not a canvas copy.** Drawing every frame to a canvas costs main thread time. The
canvas is only used for the "reduced quality" option (a pixelated copy), and it is drawn once per decoded frame:

```js
const onFrame = () => {
  if (quality > 1) draw();
  video.requestVideoFrameCallback(onFrame);
};
video.requestVideoFrameCallback(onFrame);
```

**One `<video>` per mode, `preload="none"`,** created when needed, so switching modes doesn't reload a source.

## Touch

**Horizontal scrubbers that still let the page scroll.** Give the control `touch-action: pan-y`, and with touch only
seek on a tap or a horizontal drag. A vertical swipe that starts on it then scrolls the page.

```js
el.onpointerdown = e => { seeking = true; tap = e.pointerType === "touch"; if (!tap) { el.setPointerCapture(e.pointerId); seek(e); } };
el.onpointermove = e => { if (seeking) { tap = false; seek(e); } };
el.onpointerup = e => { if (seeking && tap) seek(e); seeking = tap = false; };
```

**A horizontal scroller can swallow the first vertical swipe.** `overflow-x: auto` turns `overflow-y` into `auto`
too. If anything inside sticks out vertically, even 4 px, the scroller can scroll vertically and takes the first
vertical swipe instead of the page. Make it horizontal only:

```css
.track-scroll { overflow: auto hidden; }
```

**Turn off pinch and double-tap zoom without breaking scrolling:** `html { touch-action: pan-x pan-y; }`.

## Layout details

**Pixel fonts sit to the right of their box.** Silkscreen draws every letter about `.11em` from the left edge, so a
big heading looks indented next to the text under it. Pull left-aligned pixel headings back:

```css
h2 { margin-left: -.11em; }
```

Measure the offset for your font with `canvas.measureText(text).actualBoundingBoxLeft`.

**Container queries for a timeline ruler.** The ruler grows with the zoom, so it adapts to its own width, not the
screen's: odd seconds are hidden when it is narrow.

```css
.track-wrap { container-type: inline-size; }
@container (max-width: 520px) { .ruler span.odd { display: none; } }
```

**Copy to the clipboard and open a link in the same click.** Start the copy first, while the page has focus, then
call `window.open` synchronously in the handler, or the browser treats it as a popup:

```js
button.onclick = () => {
  navigator.clipboard.writeText(username).catch(copyWithTextarea);
  open(profileUrl, "_blank", "noopener");
};
```

## Testing

Benchmarks and functional checks run with `playwright-core` driving the installed Edge (`channel: "msedge"`), on
desktop and on an emulated phone (390x844, 3x density, touch, CPU 4x slower). Two things to know when measuring
frames:

- The first pass over a page includes one-time GPU work (first raster, shader compilation). Scroll twice and
  measure the second pass to see the steady state.
- Results are noisy. Compare two builds with several alternating runs before keeping a change.
