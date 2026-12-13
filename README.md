# Elite AI Bridge Voices

Unofficial copies of the two free, offline text-to-speech models that [Elite AI Bridge](https://github.com/CoreDynamicsDev/Elite-AI-Bridge-Download) uses for its ship voice. They are kept here so the Bridge can still set up its voice if the original download pages ever go away.

These are **not** the official sources, and this project is **not affiliated** with Supertone Inc., hexgrad, or the kokoro-onnx project. The files are exact, unmodified copies: every file is listed with its SHA-256 checksum, and the Bridge only uses a file whose size and checksum match.

You don't need to download anything from here yourself. The Bridge does it during setup (Supertonic) or the first time you pick the KOKORO voice engine (Kokoro).

## Releases

| Release | What it is | Original source | License |
|---|---|---|---|
| `supertonic-3` | Supertonic 3 voice model by Supertone Inc. (18 files) | huggingface.co/Supertone/supertonic-3 | BigScience OpenRAIL-M, see `supertonic-LICENSE.txt` |
| `kokoro-v1.0` | Kokoro-82M v1.0 voice model by hexgrad, as ONNX files (2 files) | github.com/thewh1teagle/kokoro-onnx, release model-files-v1.0 | Apache License 2.0, see `LICENSE-Apache-2.0.txt` |

Each release includes its license file, a NOTICE with where the files came from, and SHA256SUMS.txt.

## Supertonic 3: use restrictions

The Supertonic model is licensed under the BigScience OpenRAIL-M license. If you use or pass on these files, that license and its use restrictions (Attachment A of `supertonic-LICENSE.txt`) apply to you. Among other things you may not use the model to break the law, to impersonate others without consent, to harass or defame, or to present its speech as human without saying it is machine-generated. Read the full license before using the files.

## Kokoro

Kokoro-82M is licensed under the Apache License 2.0. The ONNX files are the ones published by the kokoro-onnx project, unchanged.

## Contact

coredynamicsdev@gmail.com
