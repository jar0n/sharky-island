# Sharky Island 🏝️

An interactive animated visualization featuring seagulls soaring through the sky and sharks swimming in the ocean around a tropical island.

## Features

- **Animated Seagulls**: Watch seagulls fly across the sky with realistic wing-flapping animations
- **Swimming Sharks**: Sharks patrol the waters with tail-swinging movements
- **Interactive**: Click anywhere to add more creatures
  - Click in the sky (top half) to add seagulls
  - Click in the water (bottom half) to add sharks
- **Beautiful Scene**: Includes animated clouds, waves, and a tropical island with a palm tree

## How to Run

Simply open `index.html` in any modern web browser. No dependencies or build steps required!

```bash
# Open directly in browser
open index.html

# Or use a simple HTTP server
python -m http.server 8000
# Then visit http://localhost:8000
```

## Controls

- **Click**: Add seagulls (top half of screen) or sharks (bottom half of screen)
- Watch the counter in the bottom-left to see how many creatures you've created

## Technical Details

Built with vanilla JavaScript and HTML5 Canvas for smooth animations. Features include:
- Object-oriented creature classes
- Smooth animation loops using requestAnimationFrame
- Realistic movement patterns with sine waves for natural motion
- Responsive canvas that adapts to window size

Enjoy watching the wildlife on Sharky Island!
