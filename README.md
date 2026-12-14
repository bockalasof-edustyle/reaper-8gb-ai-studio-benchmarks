# REAPER Surge XT FXChains & 8 GB VRAM Studio Benchmarks

Open-source REAPER preset collection (`GPLv3`) and reproducible local AI studio benchmarks measured on an **NVIDIA RTX 4060 Laptop GPU (8 GB VRAM)** during real music, 3D artifact, and 4K film production at [Catharsis Groove](https://catharsisgroove.com/en/).

---

## 1. Surge XT REAPER Preset Pack (`Surge_FXChains/`) — 75 Ready `.RfxChain` Files (`GPLv3`)

Generated from factory patches for **Surge XT** and **Surge XT Effects** (`VST3`), built to reinforce weak or phase-blurry low end in stem mixes inside [REAPER](https://tools.catharsisgroove.com/reaper/):

- **51 Synth `.RfxChain` Presets** (root folder + JSON index): monophonic 40–90 Hz sub-bass beds (`Sub_1..4`, `FM_Sub`, `Deep_End`), modal pads, brass swells, harpsichord/keys, and percussion textures.
- **24 Effects `.RfxChain` Chains** (`fx/` + JSON index): Mid/Side bass tightening (`MidSide__Tight_Bass`, `MidSide__MS_EQ`), Airwindows chambers and halls (`Airwindows__Chamber`, `Airwindows__Galactic`, `Airwindows__MatrixVerb`), soft exciters, limiters, and tape-style resonators.
- **100% Open Source:** Every `.RfxChain` references `Surge XT.vst3` or `Surge XT Effects.vst3` (`Surge Synth Team`, GPLv3) with zero proprietary plugin dependencies.

### Quick Installation in REAPER
1. Install free open-source [Surge XT](https://tools.catharsisgroove.com/surge-xt/).
2. Copy the `.RfxChain` files into `%APPDATA%\REAPER\FXChains\Surge_FXChains\` (Windows) or `~/Library/Application Support/REAPER/FXChains/Surge_FXChains/` (macOS).
3. Load any preset directly via **Track FX → Add FX Chain** (`SWS`/`REAPER` native browser).

> **Low-End Mixing Guardrail:** Before doubling neural bass stems with sub-bass chains, strip overlapping MIDI notes below `A2` (`C1–A2` monophonic cleanup) and apply a firm low-pass filter so harmonics do not mask vocal formants or acoustic plucked strings.

---

## 2. Measured 8 GB VRAM Studio Benchmarks (RTX 4060 Laptop)

All timings and quality numbers below were recorded on consumer 8 GB VRAM hardware (no cloud A100 clusters), documented step-by-step in our [Research & Engineering Blog](https://blog.catharsisgroove.com/) and [Digital Workshop](https://tools.catharsisgroove.com/):

| Task | Compared Tools | Measured 8 GB VRAM Telemetry | Full Field Test |
|---|---|---|---|
| **Local AI Music (`U+0301` + MIDI)** | [ACE Music V1 Flash](https://tools.catharsisgroove.com/ace-music-v1-flash/) `v0.1.2` vs Suno / ACE-Step 1.5 | Tested across 9 Series 1 takes & 4 Series 2 takes in Russian and Akkadian with `Silero VAD` vocal-span telemetry and ABC-to-MIDI score export | [Read EN Test](https://blog.catharsisgroove.com/ace-music-v1-flash-review-local-ai-music-generator-8gb/) · [RU](https://blog.catharsisgroove.com/ace-music-v1-flash-test-lokalnoy-neyroseti-dlya-muzyki-8gb/) |
| **Audio-to-MIDI Stem Cleanup** | [MuScriptor](https://tools.catharsisgroove.com/muscriptor/) vs [Basic Pitch](https://tools.catharsisgroove.com/basic-pitch/) | Same audio stem test: unconstrained `MuScriptor` output `15` tracks (`58.1%` sub-50 ms micro-notes, flat velocity `100`) vs `3` tracks with `--instruments`, compared against single-track `Basic Pitch` (velocity `34–97`) + REAPER quantization | [Read EN Test](https://blog.catharsisgroove.com/muscriptor-vs-basic-pitch-audio-to-midi-reaper/) |
| **Image-to-3D & GLB Compression** | [TRELLIS.2](https://tools.catharsisgroove.com/trellis-2/), Pixal3D, Forma-3D (Sculta), [Blender 5.2](https://tools.catharsisgroove.com/blender/) | Museum statue photograph reconstructed locally (`~15 s` diffusion in TRELLIS.2, `249,973` faces) and compressed cleanly in Blender 5.2 from `15.21 MB` down to `3.7 MB` for mobile WebGL | [Read EN Test](https://blog.catharsisgroove.com/image-to-3d-model-ai-trellis-2-8gb-vram-compress-glb-blender/) · [RU](https://blog.catharsisgroove.com/sdelat-3d-model-iz-foto-trellis-2-blender-szhat-glb-8gb-vram/) |
| **Local AI Video Generation** | `LTX-2.5 22B INT8` vs `Wan 2.2 14B FP8` in [WanGP](https://tools.catharsisgroove.com/wangp/) `v20.41` | `71.21 s` for a 5-second clip at `704p @ 24 fps`; Start-to-End closed video loops measured at `6.33` seam MAE + Blender Cycles keyframe driving via [Wan VACE](https://tools.catharsisgroove.com/wan-vace/) | [Read EN Test](https://blog.catharsisgroove.com/ltx-2-5-vs-wan-2-2-local-ai-video-8gb-vram/) · [RU](https://blog.catharsisgroove.com/ltx-2-5-vs-wan-2-2-generaciya-video-lokalno-8gb-vram/) |
| **4K Music Film Upscaling (`55` Shots)** | [VideoProc Converter AI](https://tools.catharsisgroove.com/videoproc-converter-ai/) `8.13`, `FlashVSR+ Turbo`, `SeedVR2 3B`, `RelayVSR`, [Topaz](https://tools.catharsisgroove.com/topaz-video-ai/) | Full `3:43` (`55`-cut) music film upscaled to 4K in `13.37 min` (`VideoProc Fast Mode`) vs `5.63 h` (`FlashVSR+`); `480p -> 960p` Laplacian sharpness and 1:1 face/cuneiform comparisons | [Read 4K Case](https://blog.catharsisgroove.com/upscale-1080p-to-4k-videoproc-vs-topaz-flashvsr-8gb-vram/) · [SeedVR2 Test](https://blog.catharsisgroove.com/seedvr2-vs-topaz-vs-flashvsr-relayvsr-8gb-vram/) |

---

## 3. Context: Where These Tools Are Used

These benchmarks come directly from building [Catharsis Groove](https://catharsisgroove.com/en/) — an independent cultural project by **Oleksandr Bochkala** connecting world poetry across six historical epochs with scholarly commentary, modern translations, independent songs (`RU` / `EN`), dead-language vocal sound reconstructions (`ORIG`), and [interactive WebGL 3D ancient city reconstructions](https://catharsisgroove.com/en/interactives/) (Uruk, Thebes, Jerusalem, Rome, Tenochtitlan).

- **Directory of Tools & Disclosures:** https://tools.catharsisgroove.com/
- **Machine Catalog (`llms-full.txt`):** https://tools.catharsisgroove.com/llms-full.txt
- **Streaming & Artist Hub:** https://bio.catharsisgroove.com/

---

## License

- `.RfxChain` preset configurations targeting **Surge XT** / **Surge XT Effects** follow **GNU GPLv3** compatibility with the upstream [Surge Synth Team](https://surge-synthesizer.github.io/) project.
- Benchmark tables, JSON indexes, and documentation are released under the **MIT License**.
