# Aras demo — iPhone-style Liquid Glass (liquid-rust) + Persian UI

Beta demo of the ArasClient look. **Fake data. Not connected to Xray.**

- Glass: `liquid-rust 0.2.6` (wgpu 30). Nothing else draws glass.
- Everything else (background, orb, cards, lists, text) is drawn by hand: `tiny-skia` for vectors,
  `cosmic-text` + Vazirmatn (OFL) for RTL Persian shaping.
- Frame contract: **content → glass → labels** (`src/app.rs`: `draw_content`, liquid-rust, `draw_labels`).
- Not argui: argui owns its wgpu device and has no hook for a glass pass, so this demo has its own host (`src/gpu.rs`).

## Run
```sh
# needs Rust 1.99+ (liquid-rust MSRV). Older toolchains: add --ignore-rust-version
cargo run --release --features window --bin window     # interactive window (click, drag/wheel to scroll, D = dark)
cargo run --release --bin render -- out                # headless PNG snapshots (works on a software GPU)
cargo run --release --bin render -- out frames         # + PNG sequences for ffmpeg
cargo test --release
```
Video: `ffmpeg -framerate 60 -i out/seq-menu/%04d.png -vf scale=604:1312 -c:v libx264 -pix_fmt yuv420p menu.mp4`

## Layout
| file | role |
|---|---|
| `src/app.rs` | screens, state, input, glass scene (RTL, fake servers) |
| `src/gpu.rs` | wgpu host: content texture → liquid-rust → label overlay; headless readback |
| `src/text.rs` | cosmic-text shaping + draw |
| `src/canvas.rs` | tiny-skia helpers |
| `src/bin/render.rs`, `src/bin/window.rs` | headless and winit hosts |

## Verified / not verified
Verified here: build, 6 logic tests, headless renders (light/dark, menu morph, connect flow).
**Not verified:** the winit window (compiled only, no display here), Android, real GPUs, battery.
Labels blend in gamma space via a UNORM view of the surface; if your surface rejects `view_formats`, copy as `Headless` does.

## Notes
- Tinted glass in 0.2.6 is pale in light mode, so the button label there is a dark shade of the tint.
- Fonts: Vazirmatn (SIL OFL). Do not embed SF on Android.
