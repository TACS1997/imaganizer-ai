# Imaganizer AI

The image-recognition model used by the **Imaganizer** Android app (Auto-organize and look-alike duplicates).

The app downloads these files once, the first time they're needed, checks each one against its SHA-256 below, and then runs them **only on the phone**. No photos or other data are ever sent anywhere.

## Files (release `model-v2`, used by Imaganizer 1.2 and later)

| File | Size | SHA-256 |
|---|---|---|
| `siglip256_image.onnx` | 186,048,955 bytes | `e602d08dcca4745827b304f7130ac80701a603421c173447dfa906692129afba` |
| `siglip256_text.onnx` | 260,081,774 bytes | `99fbe7ec9c8fea5b8e703419d11c69b2c5d4c4490a4bdcfac2b09326a42bdd49` |

## Older files (release `model-v1`, Imaganizer 1.0 and 1.1)

| File | Size | SHA-256 |
|---|---|---|
| `siglip_image.onnx` | 185,956,315 bytes | `9fd1ef54a3255fbfafee1ac522a58691cd9cf706fb95a3c6a5e412d61e4f3c5e` |
| `siglip_text.onnx` | 260,081,774 bytes | `74d45044545bd9f9964360c0b891b12f248b42a7aef436938b400afc97db2ff3` |

## Model and licence

These files are modified versions of **SigLIP 2** ([google/siglip2-base-patch16-224](https://huggingface.co/google/siglip2-base-patch16-224) and [google/siglip2-base-patch16-256](https://huggingface.co/google/siglip2-base-patch16-256)), © Google LLC, licensed under the [Apache License 2.0](LICENSE). The changes made for Imaganizer are listed in [NOTICE](NOTICE).

## Privacy

See the [privacy policy](https://tacs1997.github.io/imaganizer-ai/privacy).
