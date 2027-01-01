# awesome-tiny-models

A curated list of **tiny AI models that run on-device** — small enough for phones, laptops and browsers. No GPU, no cloud, no API key. If it needs a datacenter, it doesn't belong here.

**Inclusion bar:** downloadable weights, runs on consumer hardware (phone / laptop CPU / browser WASM), and small — roughly under ~200 MB, ideally far less. Every entry lists its real download size.

## Speech recognition (ASR)

| Model | Size | Languages | Runs on | Notes |
|---|---|---|---|---|
| [tinyasr](https://github.com/dkaraush/tinyasr) | ~30–38 MiB per model | 75 | Mobile, desktop, browser (WASM) | INT4-quantized Zipformer2/Zapformer RNN-T & TDT transducers. Streaming pass gives text as you speak; open sentence re-decoded with full context at pause. Zero-dependency Rust core. Benchmarked on FLEURS / Common Voice. |

## Text-to-speech (TTS)

| Model | Size | Languages | Runs on | Notes |
|---|---|---|---|---|
| [NeuTTS Mini 1](https://github.com/neuphonic/neutts) | ~81 MB (Q8_0 GGUF) | 9 (EN/FR/DE/ES/PT/IT/KO/ZH/JA) | Phones, laptops, servers — CPU only, no PyTorch | 37M backbone + 16.8M decoder, 24 kHz streaming audio, zero-shot voice cloning from a 3–10s reference clip. Ships GGUF + Apple CoreML. Weights on [Hugging Face](https://huggingface.co/neuphonic/neutts-mini-1). |
| [lvdou-tts （绿豆 TTS)](https://github.com/di404/lvdou-tts) | 89 KB | Chinese (pinyin input) | Browser (offline), CLI (C++20) | A complete Chinese neural TTS in a single 89 KB model file. 2.82% character error rate on 100 test sentences, UTMOS 3.38. Hanzi-to-pinyin via the companion [zhima-tts](https://github.com/di404/zhima-tts) model. [Live demo](https://di404.github.io/lvdou-tts/). Code MIT; model weights non-commercial only (trained on DataBaker BZNSYP corpus). |

## Image generation

| Model | Size | Output | Runs on | Notes |
|---|---|---|---|---|
| [Neuron.ttf](https://github.com/M4cs/Neuron.ttf) | 12.5 MB | 192×128 images, ~300 ms | Anywhere with a compatible text renderer — no GPU, no dependencies | Text-conditioned latent diffusion compiled into a TrueType font file: a standard OpenType text engine runs the sampling steps and draws the image. Type a prompt, add a string of noise, change the font. Includes training code, compiler, no-script demos. [Live demo](https://glyphs.maxbridgland.com/neuron). |

## Contributing

PRs welcome. One model per PR, with: link to code/weights, **actual download size**, languages/modalities, what hardware it realistically runs on, and license. No cloud-only APIs, no "tiny" 7B models.
