# Speech-to-Text Accuracy: Research Summary & Known Limitations


## Research by topic

### 1. Whisper hallucination on silence / non-speech audio
- [A possible solution to Whisper hallucination · openai/whisper Discussion #679](https://github.com/openai/whisper/discussions/679)
- [Whisper Hallucination on Silence: Why Your Transcript Loops the Same Phrase](https://dev.to/nareshipme/whisper-hallucination-on-silence-why-your-transcript-loops-the-same-phrase-2pg4)
- [Investigation of Whisper ASR Hallucinations Induced by Non-Speech Audio (arXiv 2501.11378)](https://arxiv.org/pdf/2501.11378)
- [Calm-Whisper: Reduce Whisper Hallucination On Non-Speech By Calming Crazy Heads Down (arXiv 2505.12969)](https://arxiv.org/pdf/2505.12969)
- [Silero-VAD Meta Hallucinations · faster-whisper Issue #843](https://github.com/SYSTRAN/faster-whisper/issues/843)

### 2. faster-whisper / CTranslate2 — repetition control, hotwords, offline model conversion
- [faster-whisper transcribe.py source](https://github.com/SYSTRAN/faster-whisper/blob/master/faster_whisper/transcribe.py)
- [usage of new added parameters (repetition_penalty and no_repeat_ngram_size) · Issue #478](https://github.com/SYSTRAN/faster-whisper/issues/478)
- [Transcription Options and Configuration | DeepWiki](https://deepwiki.com/SYSTRAN/faster-whisper/4.3-transcription-options-and-configuration)
- [Converting a Fine-Tuned Whisper Model to Faster-Whisper Using CTranslate2](https://medium.com/@balaragavesh/converting-your-fine-tuned-whisper-model-to-faster-whisper-using-ctranslate2-b272063d3204)
- [Is there a way to convert a regular model.pt to a CTranslate2 model? · Discussion #235](https://github.com/SYSTRAN/faster-whisper/discussions/235)
- [Accelerate the Whisper decoding with CTranslate2 · openai/whisper Discussion #937](https://github.com/openai/whisper/discussions/937)

### 3. Arabic dialect (Gulf/Saudi) ASR limitations
- [Overcoming Data Scarcity in Multi-Dialectal Arabic ASR via Whisper Fine-Tuning (arXiv 2506.02627)](https://arxiv.org/html/2506.02627v1)
- [VoxArabica: A Robust Dialect-Aware Arabic Speech Recognition System (arXiv 2310.11069)](https://arxiv.org/pdf/2310.11069)
- [ELYADATA & LIA at NADI 2025: ASR and ADI Subtasks (arXiv 2511.10090)](https://arxiv.org/pdf/2511.10090)
- [Arabic LLMs for Banking, Telecom and Government in GCC](https://makitsol.com/arabic-llms-for-banking-telecom-and-government-in-gcc/)

### 4. Call center audio architecture — mono vs. dual-channel, diarization
- [Dual Channel Recordings – Talkdesk Knowledge Base](https://support.talkdesk.com/hc/en-us/articles/115002325846-Dual-Channel-Recordings)
- [Using multichannel and speaker diarization — AssemblyAI](https://www.assemblyai.com/blog/multichannel-speaker-diarization)
- [Could transcription natively support stereo audio with unique speakers on each channel? · openai/whisper Discussion #1026](https://github.com/openai/whisper/discussions/1026)
- [Top 8 speaker diarization libraries and APIs in 2026 — AssemblyAI](https://www.assemblyai.com/blog/top-speaker-diarization-libraries-and-apis)

### 5. pyannote speaker-diarization-3.1 architecture/dependencies
- [pyannote/speaker-diarization-3.1 · Hugging Face](https://huggingface.co/pyannote/speaker-diarization-3.1)
- [pyannote/segmentation-3.0 · Hugging Face](https://huggingface.co/pyannote/segmentation-3.0)
- [Benchmarking Diarization Models (arXiv 2509.26177)](https://arxiv.org/pdf/2509.26177)

## Limitations of Whisper / STT — why 100% accuracy isn't achievable

- **Hallucination on silence/low-signal audio is a structural property of the model, not a bug in any one pipeline.** Whisper is documented — across OpenAI's own GitHub discussions, a dedicated arXiv study ([2501.11378](https://arxiv.org/pdf/2501.11378)), and follow-up work proposing architectural fixes by suppressing specific "hallucinating" attention heads ([Calm-Whisper, 2505.12969](https://arxiv.org/pdf/2505.12969)) — to fabricate plausible-sounding text when fed silence or ambiguous audio. This is mitigated, never fully eliminated, by VAD filtering and decoding thresholds.

- **The original Whisper decoding API had no repetition-suppression mechanism at all.** `faster-whisper`/CTranslate2 had to add `repetition_penalty` and `no_repeat_ngram_size` as new parameters ([Issue #478](https://github.com/SYSTRAN/faster-whisper/issues/478)) — itself evidence this was a known, unaddressed gap in the base model's design. Even these added controls reduce the *likelihood* of repetition loops; they don't guarantee zero.

- **Gulf/Saudi dialectal Arabic is an active, unsolved research problem, not something solved by better prompting.** Multiple 2025–2026 papers exist specifically because vanilla Whisper's accuracy on Arabic dialects (vs. Modern Standard Arabic) is insufficient without dedicated fine-tuning ([2506.02627](https://arxiv.org/html/2506.02627v1), [VoxArabica](https://arxiv.org/pdf/2310.11069), [NADI 2025 shared task](https://arxiv.org/pdf/2511.10090)). There is no verified, production-ready Gulf-dialect Whisper checkpoint available to simply plug in — closing this gap requires real fine-tuning investment on real, annotated call data.

- **Mono-recorded crosstalk is an information-theoretic limitation, not a model weakness.** Once two speakers are mixed into a single audio channel, the information about which sound came from which speaker is genuinely destroyed — no ASR model, however advanced, can perfectly recover it after the fact. This is precisely why the contact-center industry standard is dual-channel recording ([Talkdesk](https://support.talkdesk.com/hc/en-us/articles/115002325846-Dual-Channel-Recordings), [AssemblyAI](https://www.assemblyai.com/blog/multichannel-speaker-diarization)) — the fix happens at the recording stage, not the transcription stage.

- **Prompt-based vocabulary hints are a soft bias, not a hard constraint.** In internal testing, a domain vocabulary hint fed to the model occasionally leaked verbatim into the transcript at a low-confidence moment in the audio — demonstrating that prompt conditioning nudges the model's output but cannot guarantee a specific word is transcribed correctly.

- **Digit sequences and proper nouns are consistently the least reliable content category.** In the same internal testing, a spoken identification number and a name spoken at the very start of a call were the least reliable parts of the transcript — this matches the general, well-established ASR pattern where numeric strings and named entities carry the highest word-error rates of any content type, independent of which STT engine is used.

- **Bottom line:** every mitigation applied to this pipeline (VAD-aligned chunking, decoding-temperature fallback, hallucination filtering, prompt tuning, speaker diarization) reduces error rate, but each addresses a *documented, published* category of STT limitation — none are pipeline bugs still being "fixed." Several of the underlying problems (dialect coverage, non-speech hallucination, mono-channel crosstalk) are treated as open research problems in the current literature, not solved ones.
