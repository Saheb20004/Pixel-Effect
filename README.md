# Pixel Effect

A pure CSS + vanilla JS hover effect where buttons dissolve into scattered pixels on hover.

## Demo

Two buttons centered on a dark background. On hover, each button's surface breaks apart into small colored pixels that scatter and fade away, revealing the button label underneath.

## How It Works

- Each `.pixel-btn` is filled with a grid of 10×10px `div` pixels via JavaScript on load
- On hover, pixels translate to random offsets (`--tx`, `--ty`) and fade to `opacity: 0` with staggered transition delays
- Button color is customizable per instance via the `--clr` CSS variable

## Usage

```html
<button class="pixel-btn">
  <span>Your Label</span>
  <div class="pixel-container" style="--clr:#00ffe5;"></div>
</button>
```

Change `--clr` to any color to customize the pixel effect per button.

## Files

| File | Description |
|------|-------------|
| `index.html` | Markup + pixel grid generation script |
| `style.css` | Button styles and pixel animation |

## Tech Stack

- HTML5
- CSS3 (custom properties, transitions)
- Vanilla JavaScript
