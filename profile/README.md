<img src="assets/whisperbook-logo.png" width="104" height="104" align="right" alt="">

# Whisperbook

Whisperbook turns books into speech on Android. Import a story, listen in English or French, and give characters their own voices. With the voice packs installed, the phone can prepare and play a book offline.

[Android app](https://github.com/whisperbook-app/whisperbook-android) · [Integration workspace](https://github.com/whisperbook-app/rune-whisperbook) · [Speaker ranker](https://huggingface.co/chakibmed/literary-speaker-attribution-ettin-150m) · [PDNC dataset](https://huggingface.co/datasets/chakibmed/literary-speaker-attribution-pdnc)

Whisperbook is a personal, experimental open-source project built with help from Claude Code and Codex. The Android app is currently available as source for local builds.

## What you can do

- **Bring your own text.** Import plain text, EPUB, a PDF with embedded text, or a supported HTTPS link. Scanned pages need OCR before import.
- **Listen by chapter.** Choose chapters to prepare and play available audio while more selected chapters are generated. The reader keeps your listening position.
- **Edit the cast.** Review suggested speakers, correct a line’s attribution, and choose character voices. Uncertain dialogue can stay unresolved.
- **Prepare books on the phone or a paired server.** Local processing is the default. You can choose a paired Companion for supported preparation stages during import.

<details>
<summary>Android reader preview</summary>

<p>
  <img src="https://raw.githubusercontent.com/whisperbook-app/rune-whisperbook/b698fb3ca02e5c4984a6f2a5778293cb87e2b10d/docs/architecture/reviews/assets/2026-11-16-end-of-story/shelf-day.png" width="180" alt="The Whisperbook shelf shows The Lamp Keeper as heard to the end.">
  <img src="https://raw.githubusercontent.com/whisperbook-app/rune-whisperbook/b698fb3ca02e5c4984a6f2a5778293cb87e2b10d/docs/architecture/reviews/assets/2026-11-16-voice-run/reading-while-playing.png" width="180" alt="The Android reader highlights the active passage above the playback controls.">
</p>

Prototype captures from the November 2026 verification notes.

</details>

## How a book becomes audio

![Illustrated workflow from Android import, document extraction and speaker proposals to script planning, speech synthesis and playback.](assets/book-to-audio.webp)

<details>
<summary>Workflow in text</summary>

1. **Import.** Android reads a file or fetches a source from an HTTPS link.
2. **Prepare the text.** Document extracts chapters and reading blocks and maps passages to their source.
3. **Propose speakers.** Cast identifies dialogue and suggests characters and speakers from source evidence.
4. **Plan the narration.** Conductor keeps the accepted cast, corrections, and voice choices and produces an ordered script.
5. **Render audio.** Voice synthesizes speech and produces timing information. Conductor accepts verified takes for playback.
6. **Play the book.** Android uses Media3 to play the accepted takes.

</details>

The Kotlin/Compose app calls the native processors through JNI and their C interfaces. The components exchange versioned, content-addressed artifacts defined in the shared contracts. [Pipeline contracts and artifact flow](https://github.com/whisperbook-app/rune-whisperbook/blob/main/docs/architecture/pipeline-contracts.md)

## Repositories

| Repository | What you’ll find |
|---|---|
| [Android](https://github.com/whisperbook-app/whisperbook-android) | Kotlin/Compose reader, import, native composition, model setup, and Media3 playback |
| [Document](https://github.com/whisperbook-app/whisperbook-document) | Text, HTML, EPUB, and PDF extraction with source-mapped reading blocks |
| [Cast](https://github.com/whisperbook-app/whisperbook-cast) | Dialogue segmentation, character candidates, and speaker attribution for English and French fiction |
| [Conductor](https://github.com/whisperbook-app/whisperbook-conductor) | Accepted book state, corrections, narration planning, and audio take adoption |
| [Voice](https://github.com/whisperbook-app/whisperbook-voice) | Voice suggestions, speech synthesis, utterance timing, and WAV export |
| [Companion](https://github.com/whisperbook-app/whisperbook-companion) | Optional self-hosted HTTPS job runner for a paired reader |
| [Contracts](https://github.com/whisperbook-app/whisperbook-contracts) | JSON schemas, operation semantics, and conformance fixtures |
| [Speaker Model](https://github.com/whisperbook-app/whisperbook-speaker-model) | English ranker training, evaluation, and runtime exports |
| [Integration workspace](https://github.com/whisperbook-app/rune-whisperbook) | Architecture decisions, end-to-end checks, native packaging, and verification records |

## Models, data, and evaluation

| Component | Available material |
|---|---|
| Narration | Supertonic 3 for English and Piper Siwis and Tom for French. The app verifies downloaded or imported packs against pinned SHA-256 digests. |
| English speaker ranker | Ettin 150M scores candidate speakers for dialogue that Cast’s rules leave unresolved. The model card documents the ONNX CPU pack, the Adreno GPU export, and the companion files for a separately prepared Hexagon NPU pack. |
| Ranker data | 2,628 scenes from 20 English novels, with human Project Dialogism Novel Corpus (PDNC) quotation labels aligned to Whisperbook dialogue spans. Train, validation, and test splits are separated by novel. |

The ranker can abstain. Its evaluations report precision and coverage on specific novel splits. The Dickens result is sensitive to the rule used to match bare surnames. Hardware measurements are tied to the device and model pack in the test. [Evaluation record](https://github.com/whisperbook-app/whisperbook-speaker-model/blob/main/docs/phase-1.md) · [Model card](https://huggingface.co/chakibmed/literary-speaker-attribution-ettin-150m) · [Dataset card](https://huggingface.co/datasets/chakibmed/literary-speaker-attribution-pdnc)

## Build and validate

1. **Build the Android reader.** The app README lists the JDK, Android SDK/NDK, CMake, and ARM64 library requirements and the Gradle commands for a debug build and device tests. [Android build guide](https://github.com/whisperbook-app/whisperbook-android#build-and-test)
2. **Work on one component.** The processor READMEs document their CLI, C interface, and tests. The contracts repository validates the wire formats with authored fixtures. [Contracts validation](https://github.com/whisperbook-app/whisperbook-contracts#validate-the-specification)
3. **Run the whole pipeline.** The integration workspace documents the sibling checkout layout, diagnostic runs, and native packaging. Check the Android verification record for which builds and devices have been exercised. [Integration checks](https://github.com/whisperbook-app/rune-whisperbook#run-the-integration-checks) · [Android verification](https://github.com/whisperbook-app/whisperbook-android/blob/main/VERIFICATION.md)

## Privacy and licences

Books and narration are processed locally by default. Network access is used when you download a model pack, import an HTTPS source, or select a paired Companion for preparation. The Companion receives the book inputs needed by the selected stages. Sending content-free diagnostics to the paired server is a separate opt-in. [Android models and network access](https://github.com/whisperbook-app/whisperbook-android#models-and-network-access)

Whisperbook source uses the MIT licence. Model weights, training annotations, and native runtimes carry their own terms. See the notices before bundling native libraries or redistributing model packs. [Android third-party notices](https://github.com/whisperbook-app/whisperbook-android/blob/main/THIRD_PARTY_NOTICES.md) · [Speaker model licence ledger](https://github.com/whisperbook-app/whisperbook-speaker-model/blob/main/LICENCES.md)

## Report an issue

For an import, reader, or playback problem, open an issue in Android. For a processor or model issue, use the matching repository above. Include the commit or app version, a minimal reproduction, and the device and selected pack when they matter. Use a public-domain or authored sample for book-specific bugs. [Android issues](https://github.com/whisperbook-app/whisperbook-android/issues)
