# Avatar Benchmark

Compare how avatar models animate the same portrait and audio on a single NVIDIA A800 (80 GB). The four benchmark conditions pair half-body and full-body references with short and long audio clips.

[Model runners](test/) · [Run reports](output/) · [Benchmark inputs](input.md)

## Visual comparisons

Each grid shows the reference image and eight model outputs at the same playback time. The loops show the first 2.5 seconds. The five-second videos use one shared copy of the driving audio.

### Speech · half-body reference

![Half-body speech comparison with the reference and eight labeled model outputs](docs/media/half-short.gif)

[Watch with audio (MP4)](docs/media/half-short.mp4) · `C_half_short` · 5.4 s input

### Singing · full-body reference

![Full-body singing comparison with the same eight models in the same order](docs/media/full-short.gif)

[Watch with audio (MP4)](docs/media/full-short.mp4) · `C_full_short` · 8.6 s input

### Long speech · late frames

![At 90 and 55 seconds, StableAvatar and LiveTalk still have frames in both runs. EchoMimic v2 ends at 14 seconds.](docs/media/long-speech.jpg)

The top row shows `C_half_long` at 90 s of a 100 s input. The bottom row shows `C_full_long` at 55 s of a 60 s input. The EchoMimic v2 runner caps output at 336 frames (14 s). [EchoMimic v2](output/echomimic_v2_newphase4/results.md) · [StableAvatar](output/stableavatar_newphase4/results.md) · [LiveTalk](output/livetalk_newphase4/results.md)

## Quick start

On a Linux GPU host, install EchoMimic v2 and its accelerated checkpoints under `models/echomimic_v2/` and prepare its Conda environment. Update both scripts to point to your checkout, Conda installation, and environment. Then run them from the benchmark repository root. [Upstream setup](https://github.com/antgroup/echomimic_v2) · [Tested revision and assets](20260308-local-assets-manifest.md)

```bash
bash test/echomimic_v2/test_echomimic_v2.sh      # Smoke test
bash test/echomimic_v2/run_phase4_filtered.sh    # Four benchmark conditions
```

The runner writes one MP4 per condition under `output/echomimic_v2_newphase4/`. Compare your settings with the [recorded configuration](output/echomimic_v2_newphase4/config.json).

## Add a model

1. Put upstream code and weights under `models/<model>/`. Add a smoke test and a condition runner under `test/<model>/`, following the [EchoMimic v2 example](test/echomimic_v2/).
2. Reuse the exact condition IDs, images, and WAVs in the [input protocol](input.md). Record any extra prompt or pose input. Mark unsupported conditions as skipped and identify prompt-only runs separately.
3. Save each output as `output/<run>/<condition_id>.mp4`. Record the checkpoint, seed, steps, resolution, and fps in `config.json`. Report actual video duration, runtime, peak GPU memory, and skips or failures in `results.md`. Keep full inference videos local. [Example report](output/infinitetalk_newphase4/results.md)
