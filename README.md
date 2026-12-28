# Quadtree demo

Collisions with a quadtree, in Rust with [macroquad](https://macroquad.rs/). Particles fall and bounce off the circle, and the tree finds the ones near it.

![White particles falling around a red circle, with the green lines of the quadtree](assets/demo.png)

A box splits in four when it holds more than 50 particles.

## Quick start

```bash
git clone https://github.com/rhighs/quadtree-demo.git
cd quadtree-demo
cargo run --release
```

## Controls

- **Mouse**: Move the player circle
- **Space**: Toggle quadtree debug lines
- **Z/X**: Decrease/Increase particle spawn rate
- **Mouse Wheel**: Adjust player circle radius

## Requirements

- Rust 1.65+
- Cargo
