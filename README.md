## LoopSlider (Vue 3, CDN)

Configurable, draggable, infinite loop image slider built with Vue 3 (no build tools required). Supports momentum, snapping, hover focus, wheel scrolling, and dynamic slide sizing.

### Quick start

- Open `index.html` in a static server, e.g.:
```bash
cd /Users/alizand/Herd/slider
python3 -m http.server 5173
# Visit http://localhost:5173
```

The page mounts a `<loop-slider>` instance using Vue 3 from a CDN.

### Usage

The slider is already wired in `index.html`:
```html
<loop-slider :images="images" :titles="titles" :config="sliderConfig"></loop-slider>
```

- `images`: Array of image URLs (required)
- `titles`: Optional array of strings (aligned by index with `images`)
- `config`: Optional object for behavior/appearance (see below)

Minimal example (inside your Vue app):
```html
<div id="app">
  <loop-slider :images="images" :config="{ visibleCount: 7, gap: 16 }"></loop-slider>
</div>

<script src="https://unpkg.com/vue@3/dist/vue.global.prod.js"></script>
<script>
const { createApp } = Vue;

const app = createApp({
  setup() {
    const images = [
      'https://images.unsplash.com/photo-1600585154526-990dced4db0d?q=80&w=1600&auto=format&fit=crop',
      'https://images.unsplash.com/photo-1501183638710-841dd1904471?q=80&w=1600&auto=format&fit=crop',
      'https://images.unsplash.com/photo-1505693416388-ac5ce068fe85?q=80&w=1600&auto=format&fit=crop',
    ];
    return { images };
  }
});

// Register the component if you copied it out of index.html
// app.component('loop-slider', LoopSlider);
app.mount('#app');
</script>
```

### Config options (with defaults)

- **slideWidth**: CSS width or px number. Default: `'clamp(180px, 26vw, 420px)'`
- **aspectRatio**: `'W / H'`, numeric ratio, or `[W, H]`. Default: `'3 / 4'`
- **visibleCount**: Odd number of visible slots. Default: `9`
- **levelScale**: Scale profile array from center outwards. Default: `[1.38, 1.22, 1.12, 1.06, 1.0]`
- **hoverScale**: Extra scale for hovered center. Default: `1.2`
- **gap**: Gap between slides (px). Default: `10`
- **radius**: Border radius (px). Default: `18`
- **snapMs**: Snap animation duration (ms). Default: `520`
- **wheelSensitivity**: Wheel multiplier. Default: `0.9`
- **inertiaMaxSpeed**: Max inertia speed (px/ms). Default: `2.2`
- **inertiaFriction**: Inertia friction (px/ms^2). Default: `0.003`
- **clickStiffness**: Spring stiffness on slide click. Default: `0.02`
- **clickDamping**: Spring damping on slide click. Default: `0.18`
- **showTitle**: Toggle floating title. Default: `true`
- **titleGapBottom**: Gap between image and title (px). Default: `25`
- **baseTitleFont**: Base title font size (px). Default: `13`
- **maxTitleFont**: Max title font size (px). Default: `18`

Example config:
```js
const sliderConfig = {
  slideWidth: 360,           // number -> px
  aspectRatio: [4, 5],       // array -> '4 / 5'
  visibleCount: 7,
  gap: 16,
  radius: 20,
  snapMs: 400,
  hoverScale: 1.15,
  wheelSensitivity: 1.0,
  showTitle: false,
};
```

### Styling via CSS variables

You can override these variables on the component root (or globally):

- `--slide-width`
- `--slide-gap`
- `--slide-radius`
- `--slide-aspect`
- `--snap-ms`

Example:
```html
<loop-slider
  :images="images"
  :config="{ visibleCount: 5 }"
  style="--slide-width: 320px; --slide-gap: 14px; --snap-ms: 420ms;"
></loop-slider>
```

### Notes

- `visibleCount` must be an odd number so the center slide is unique.
- `titles` is optional; if provided, it’s aligned by index with `images`.
- The slider uses RTL-friendly pointer events and works with mouse, touch, and trackpads.

### Browser support

Modern evergreen browsers. Uses CSS `aspect-ratio` and Pointer Events.


