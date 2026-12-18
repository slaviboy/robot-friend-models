# Robot Friend model mirror

Backup copies of the model files that the Robot Friend Android app uses. The app always downloads from the original
address first, and comes here only if that fails: the server is down, the file has been removed or moved, or what
arrives is not the right file.

The files are in the release [`models-v1`](../../releases/tag/models-v1). Each is an **unmodified** copy of the original,
byte for byte: the same size and the same SHA-256 as at the original address, and the app checks both before it uses
a file, wherever it came from.

This is not an official distribution of any of these models. Their authors publish them at the addresses below.

## The files

| File | Size | What it is | Licence | Original |
|---|---|---|---|---|
| `Qwen3-0.6B_dynamic_wi4b32_afp32.litertlm` | 343,490,560 bytes | Qwen3-0.6B by the Qwen team (Alibaba Cloud), converted for LiteRT-LM by litert-community. The app's optional local AI | Apache-2.0 | [Hugging Face, revision `8d42ab5f`](https://huggingface.co/litert-community/Qwen3-0.6B/tree/8d42ab5f1db14cad987fac57aeb17d070f9e180d) |
| `vosk-model-small-en-us-0.15.zip` | 41,205,931 bytes | Vosk small English (US) speech model by Alpha Cephei. Offline speech recognition | Apache-2.0 | [alphacephei.com](https://alphacephei.com/vosk/models) |
| `blaze_face_short_range.tflite` | 229,746 bytes | BlazeFace short-range face detector by Google (MediaPipe). Inside the app already; kept here so the app can be rebuilt | Apache-2.0 | [MediaPipe models](https://storage.googleapis.com/mediapipe-models/face_detector/blaze_face_short_range/float16/1/blaze_face_short_range.tflite), [model card](https://storage.googleapis.com/mediapipe-assets/MediaPipe%20BlazeFace%20Model%20Card%20(Short%20Range).pdf) |

SHA-256 checksums are in [`SHA256SUMS`](SHA256SUMS), also attached to the release. To check a download:

```sh
shasum -a 256 -c SHA256SUMS --ignore-missing
```

## Licences

All three files are published by their authors under the Apache License, Version 2.0. The text is in [`LICENSE`](LICENSE),
also attached to the release; the attributions are in [`NOTICE`](NOTICE). Nothing in them has been changed.

## What is not here, and why

- **The object detection model** (EfficientDet-Lite0) ships inside the app, so the app never needs to download it. A
  separate public copy waits until a licence question about it is answered.
- **The optional wake phrase model** of the app's test builds (sherpa-onnx, trained on GigaSpeech) has no licence that
  allows passing it on.
- **Weather** is a live service (MET Norway), not a file, so it cannot be mirrored.
