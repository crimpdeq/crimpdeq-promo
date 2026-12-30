# Crimpdeq promo

[![Watch the Crimpdeq video](thumbnail.jpg)](https://crimpdeq.com/#video)

A 75-second video that explains [Crimpdeq](https://crimpdeq.com): what it does, the app, the DIY hardware and
open-source firmware, the documentation, and the platform. Download it in full quality (1920 x 1080, 60 fps, with sound) from the
[latest release](https://github.com/crimpdeq/crimpdeq-promo/releases/latest). The website uses a smaller copy.

## Source

The video is made with [Bloodshot](https://github.com/anomalyco/bloodshot) (commit d40def1), in two films:

- `films/crimpdeq_promo.blood`: text, app footage, code, docs, timing and music. Renders in about 4 minutes on an M1.
- `films/crimpdeq_plates.blood`: the 3D shots. Only needed again if the hardware or camera changes; takes over an hour.

`assets/` has the 3D models, app footage, documentation pages and fonts that the films load.

## Change the text or timing

From a Bloodshot checkout, with `PROMO` set to the path of this repository:

```sh
mkdir -p target/crimpdeq
cp -R "$PROMO"/assets/. target/crimpdeq/
cp "$PROMO"/films/*.blood src/examples/studies/
./scripts/bloodshot build crimpdeq_promo
./scripts/bloodshot verify crimpdeq_promo
./target/crimpdeq_promo --render crimpdeq-promo.mp4 --preset master
```

To make the smaller copy for the website:

```sh
ffmpeg -i crimpdeq-promo.mp4 -c:v libx264 -preset veryslow -crf 25 -profile:v high -pix_fmt yuv420p \
  -c:a aac -b:a 128k -movflags +faststart web.mp4
```

Keep it under 25 MiB, the Cloudflare Pages limit for one file.

## Render the 3D shots again

Build `crimpdeq_plates`, render it with `--preset print`, and save the result as `target/crimpdeq/plates.mp4`. The
original used the Open Image Denoise library through `BLOODSHOT_DENOISE=oidn` and
`BLOODSHOT_OIDN_LIB=<path to libOpenImageDenoise>`.

`case.mov` and `board.mov` are crops of `plates.mp4` (from 9 s and 15 s), slowed to 11 s, so make them again too.

## What is shown

- The models come from case v4.1.0, PCB v4.0.0, the right-hand Photon grip from grips v0.1.0, and the platform's
  `main` branch in December 2026.
- The app footage is the real app (v4.1.0) reading a simulated device, with an example training log.
- The carabiners, cord and hand are illustrative models made for the video, not Crimpdeq products, and the kilos in
  that scene are example values.

## License

The original video, stills, footage, artwork and documentation use
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Credit Crimpdeq, identify changes and share
adaptations under the same terms. Production code in `films/` remains
available under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE).
See [LICENSE](LICENSE) for scope.

- The case, PCB and platform models in `assets/*.glb` retain the hardware
  licenses of the source revisions listed above. No branding rights are granted.
- The Photon grip in `assets/rig.glb` is [CC0](https://github.com/crimpdeq/crimpdeq-grips/blob/v0.1.0/LICENSE).
- The bundled [Inter](assets/Inter-OFL.txt) and [Space Grotesk](assets/SpaceGrotesk-OFL.txt) fonts use the SIL Open Font License.
