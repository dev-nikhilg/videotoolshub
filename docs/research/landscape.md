# Landscape research: automated AI video editing

> Status: research, discovery phase. Nothing here is a decision about features, technology or architecture.
> Researched: 2026-12-12. GitHub star counts, licences and "last push" dates were read from the GitHub API on that date and will go stale.

## How to read this document

Every significant claim carries one of these labels:

- **[Fact]**: verified in this session against the linked primary source (a GitHub repo or README, a model card, a paper or official docs).
- **[Vendor claim]**: stated by the company selling the product. It has not been independently checked.
- **[Secondary]**: found through web search summaries or third-party articles, not a primary source I opened directly.
- **[Interpretation]**: my own reading or judgement.
- **[Assumption]** / **[Unknown]**: not verified.

### How the research was done

- **Inspected directly:** GitHub repository metadata and README files (via the GitHub API), Hugging Face model metadata (licences), and the llama.cpp multimodal docs.
- **Seen only through web search summaries:** commercial product pages (Descript, OpusClip, Gling, Adobe, Blackmagic, AutoPod) and most papers. I did not open those pages in full.
- **Not done:** I ran no software and did no hands-on testing or benchmarking. Every speed or accuracy number below was published by someone else.

### Terms used

| Term | Meaning |
|---|---|
| **ASR** | Automatic speech recognition: speech to text. |
| **Word-level timestamps** | When each word starts and ends in the audio. These are what let you cut video "by editing text". |
| **VAD** | Voice activity detection: is someone speaking right now? |
| **Diarization** | Working out who spoke when (Speaker A, Speaker B…). |
| **Reframing** | Changing the aspect ratio (e.g. 16:9 landscape to 9:16 vertical) while keeping the subject in frame. |
| **NLE** | Non-linear editor: a timeline editor such as Premiere, DaVinci Resolve or Kdenlive. |
| **EDL / timeline XML** | A file that lists the edit (which source ranges go where) instead of a rendered video. An NLE can import it. |
| **Shot / scene detection** | Finding where the camera cuts from one shot to another. |

---

## 1. Real-world problems automated editors solve

[Interpretation, drawn from the products in §3] The problems fall into a few groups. They are listed roughly from most to least common in the products surveyed.

1. **Removing dead time from spoken footage.** Cutting silences, pauses, "um/uh" filler words, false starts and repeated takes. This is described as the tedious "first pass" of editing.
   - [Fact] auto-editor's README: *"Before doing the real editing, you first cut out the 'dead space' which is typically silence… Cutting these is a boring task, especially if the video is very long."* ([auto-editor](https://github.com/WyattBlue/auto-editor))
   - [Vendor claim] Gling advertises removing "bad takes, silences and filler words" from talking-head video ([gling.ai/desktop](https://gling.ai/desktop)). Descript's "Remove Filler Words" makes the same claim ([Descript](https://www.descript.com/use-cases/removing-ums-and-filler-words-from-a-recording)).
2. **Repurposing long videos into short clips.** A podcast, stream or webinar becomes vertical 9:16 clips for TikTok, Reels or Shorts. This is the most crowded category.
   - [Fact] Large open-source projects exist for exactly this: [OpenShorts](https://github.com/mutonby/openshorts) (~10.5k★), [AI-Youtube-Shorts-Generator](https://github.com/Anil-matcha/AI-Youtube-Shorts-Generator) (~6.8k★), [ClipsAI](https://github.com/ClipsAI/clipsai), [FunClip](https://github.com/modelscope/FunClip) (~6.7k★).
   - [Vendor claim] OpusClip is built around this use case ([opus.pro](https://www.opus.pro/home)).
3. **Making video accessible and watchable without sound.** Captions and subtitles, often styled and burned into the picture, plus translation.
   - [Fact] [auto-subtitle](https://github.com/m1guelpf/auto-subtitle) and [VideoLingo](https://github.com/Huanshere/VideoLingo) (~19.6k★) exist mainly for this.
4. **Fixing audio quality.** Background noise, echo and uneven levels.
   - [Vendor claim] Descript "Studio Sound" and Adobe "Enhance Speech" both advertise this ([Descript](https://www.descript.com/video-editing), [Adobe](https://www.adobe.com/products/premiere/ai-video-editing.html)).
   - [Fact] Open-source equivalents exist, e.g. [DeepFilterNet](https://github.com/Rikorose/DeepFilterNet).
5. **Multi-camera and multi-speaker switching.** Cutting to whoever is talking in podcasts and interviews.
   - [Secondary] AutoPod ([autopod.fm](https://autopod.fm/)) and DaVinci Resolve 20's "Multicam SmartSwitch" ([Blackmagic press release](https://www.blackmagicdesign.com/media/partial/release/20250404-02)).
6. **Finding things in footage.** Search, rough cuts from a script, assembling a story from many clips.
   - [Secondary] Resolve 20 "IntelliScript" builds a timeline from a text script ([Engadget](https://www.engadget.com/apps/davinci-resolve-20s-latest-ai-feature-can-create-an-entire-timeline-based-on-a-script-120009351.html)).
   - [Fact] Research systems such as LAVE ([arXiv:2402.10294](https://arxiv.org/abs/2402.10294)).
7. **Generative changes.** Extending a shot by a few frames, AI voices or dubbing, AI actors.
   - [Secondary] Adobe Generative Extend ([Adobe blog](https://blog.adobe.com/en/publish/2025/04/02/introducing-new-ai-powered-features-workflow-enhancements-premiere-pro-after-effects)).
   - [Fact] OpenShorts offers dubbing via ElevenLabs and AI actors via fal.ai, both cloud APIs ([OpenShorts README](https://github.com/mutonby/openshorts)).

**How much time this saves (weak evidence).** [Secondary] An Adobe Express survey of 384 US creators reports that 56% save more than 30 minutes per video with AI tools ([Adobe Express](https://www.adobe.com/express/learn/blog/ai-video-tools)). That is a vendor survey, and I did not find its methodology. **[Unknown]** I found no rigorous, independent data on how editing time splits across these tasks.

## 2. Representative editing requests

[Interpretation] These are the requests the surveyed tools are built to answer, phrased the way a user would make them.

| # | Request | Typical source footage | Category |
|---|---|---|---|
| R1 | "Cut out the silences and dead air." | Screen recordings, lectures, talking head | Cleanup |
| R2 | "Remove my ums, uhs and false starts." | Talking head, podcast | Cleanup |
| R3 | "I recorded several takes of each line. Keep only the best/last one." | YouTube talking head | Cleanup |
| R4 | "Add captions." / "Burn in subtitles in this style." / "Translate subtitles to Spanish." | Anything with speech | Accessibility |
| R5 | "Find the 5 most interesting 30–60s moments and make vertical clips." | Podcast, interview, stream | Repurposing |
| R6 | "Make this vertical and keep the speaker in frame." | Interview, podcast | Reframing |
| R7 | "Switch cameras to whoever is speaking." | Multi-cam podcast | Multicam |
| R8 | "Clean up the audio." | Phone or laptop mic recordings | Audio |
| R9 | "Split this into chapters / give me timestamps." | Long-form talks, tutorials | Structure |
| R10 | "Cut everything where Speaker B talks." / "Give me every part where we mention X." | Interviews, meetings | Retrieval |
| R11 | "Turn this folder of raw clips into a 60-second launch video." | Mixed B-roll + talking | Open-ended assembly |

[Interpretation] R1–R4, R8 and R9 are well defined and mostly deterministic or ASR-driven. R5, R7, R10 and R11 need judgement about content, which is where language or vision models come in.

## 3. Existing products and projects

### 3a. Commercial products (cloud or proprietary)

All rows are [Secondary]/[Vendor claim]: I saw them through search summaries and did not test them.

| Product | What it focuses on | Notes |
|---|---|---|
| **Descript** ([site](https://www.descript.com/video-editing)) | Text-based editing (edit the transcript to edit the video), filler removal, Studio Sound, "Underlord" AI agent | Underlord is described as running whole workflows from one prompt ([Descript blog](https://www.descript.com/blog/article/underlord-ai-video-editor-primer)). |
| **OpusClip** ([site](https://www.opus.pro/home)) | Long to short clips, "virality score", auto-reframe, animated captions | The 97% caption accuracy figure is the vendor's own. A third-party review says the virality score is inconsistent ([castmagic review](https://www.castmagic.io/software-reviews/opus-clip)). |
| **Gling** ([site](https://gling.ai/desktop)) | Bad takes, silences and fillers for YouTubers. Exports to NLE timelines. | Review says it lacks non-English support ([Filmora review](https://filmora.wondershare.com/video-editor-review/gling-ai-review.html)). |
| **Adobe Premiere Pro** ([helpx](https://helpx.adobe.com/product-enhancements-highlights/adobe-premiere/text-based-editing.html)) | Text-based editing, pause deletion, Auto Reframe, Enhance Speech, Generative Extend | Generative Extend uses cloud Firefly credits ([Adobe blog](https://blog.adobe.com/en/publish/2025/04/02/introducing-new-ai-powered-features-workflow-enhancements-premiere-pro-after-effects)). |
| **DaVinci Resolve 20** ([press release](https://www.blackmagicdesign.com/media/partial/release/20250404-02)) | IntelliScript (script to timeline), Multicam SmartSwitch, animated subtitles, Audio Assistant | Desktop app. Some AI features are in the paid Studio version only ([Secondary](https://petapixel.com/2025/04/04/davinci-resolve-20-delivers-more-than-100-new-features/)). |
| **AutoPod** ([site](https://autopod.fm/)) | Premiere plugin: multicam switching by mic activity, silence jump cuts, social clips | Needs manual mapping of each mic to a speaker and camera ([invideo blog, competitor](https://invideo.io/blog/ai-video-editor-vs-premiere-pro-plugins-multicam-podcasts/)). |

### 3b. Open-source projects that edit video automatically

[Fact] for stars, licence and last push (GitHub API, 2026-12-12). Descriptions come from each README.

| Project | ★ | Licence | Last push | What it does | Fully local? |
|---|---|---|---|---|---|
| [auto-editor](https://github.com/WyattBlue/auto-editor) | 6.4k | Unlicense (public domain) | 2026-12 | CLI. Cuts by **audio loudness** and/or **motion** thresholds, with margins and speed changes. Exports to Premiere, Resolve, FCP, Shotcut, Kdenlive and EDL. | **Yes.** No ML at all. |
| [unsilence](https://github.com/lagmoellertim/unsilence) | 0.6k | MIT | 2023-03 | Silence removal CLI/library | Yes. Appears unmaintained. |
| [FunClip](https://github.com/modelscope/FunClip) | 6.7k | MIT | 2026-12 | Local ASR (FunASR Paraformer), speaker ID, clip by selected text or speaker, SRT output, optional LLM clipping | ASR is local. LLM clipping goes through API gateways (OpenRouter etc.) or a local vLLM service. Mandarin-first. |
| [OpenShorts](https://github.com/mutonby/openshorts) | 10.5k | MIT | 2026-12 | Long to shorts: moment picking, 9:16 reframing (MediaPipe + YOLOv8), captions (faster-whisper), dubbing, auto-posting | Partly. The README says the moment picker can use a local LLM via `LLM_BASE_URL` (Ollama etc.), but lists a Gemini key as "required for all AI features" and uses ElevenLabs/fal.ai for voice and actors. |
| [AI-Youtube-Shorts-Generator](https://github.com/Anil-matcha/AI-Youtube-Shorts-Generator) | 6.8k | MIT | 2026-12 | Long to shorts with Whisper, LLM highlight ranking and OpenCV face-tracked crop | No. Even "local mode" needs an OpenAI or Gemini key for highlight ranking ("only the LLM step is remote"). |
| [ClipsAI](https://github.com/ClipsAI/clipsai) | 0.8k | MIT | 2024-01 | Python **library**: transcript-based clip finding + speaker-focused resizing | Yes, but needs a Hugging Face token for the gated pyannote model. Inactive since Jan 2024. |
| [video-use](https://github.com/browser-use/video-use) | 32k | MIT | 2026-10 | A "skill" that turns a coding agent (Claude Code, Codex…) into an editor: filler and retake removal, colour grade, subtitles, animations, self-check | No. Uses ElevenLabs Scribe for transcription plus a cloud LLM agent. |
| [OpenChatCut](https://github.com/0xsline/OpenChatCut) | 3.6k | **AGPL-3.0** | 2026-12 | Timeline editor + chat agent + MCP + Remotion rendering | Projects stay local. AI is "bring your own key". |
| [VideoLingo](https://github.com/Huanshere/VideoLingo) | 19.6k | Apache-2.0 | 2026-11 | Subtitle segmentation, translation, alignment, dubbing | ASR runs locally by default (Qwen3-ASR). The LLM goes through an OpenAI-compatible API. |
| [Director (VideoDB)](https://github.com/video-db/Director) | 1.6k | MIT | 2026-12 | Agent framework for video workflows | No. Built on VideoDB's cloud infrastructure. |
| [audapolis](https://github.com/bugbakery/audapolis) | 1.9k | **AGPL-3.0** | 2026-06 | Open-source Descript-style text-based editor for spoken word | Yes, local transcription. GUI app. |
| [diffusionstudio/agent](https://github.com/diffusionstudio/agent), [FFMPerative](https://github.com/remyxai/FFMPerative) | 0.3k / 0.2k | MIT | 2025-02 / 2026-06 | Natural language to video operations | Small or inactive. |

### 3c. Building blocks these projects use

[Fact] Taken from the repos and model cards. These are libraries and models, not editors.

| Job | Candidates | Licence | Notes |
|---|---|---|---|
| Media I/O, cutting, rendering | [FFmpeg](https://github.com/FFmpeg/FFmpeg), [MoviePy](https://github.com/Zulko/moviepy) (MIT), [MLT](https://github.com/mltframework/mlt) (LGPL-2.1), [libopenshot](https://github.com/OpenShot/libopenshot) (LGPL-3.0), [editly](https://github.com/mifi/editly) (MIT), [Remotion](https://github.com/remotion-dev/remotion) (custom licence, **not OSI**, GitHub reports NOASSERTION) | FFmpeg is LGPL or GPL depending on build flags | Almost every project above shells out to FFmpeg. |
| Speech to text with word timestamps | [whisper.cpp](https://github.com/ggml-org/whisper.cpp) (MIT), [faster-whisper](https://github.com/SYSTRAN/faster-whisper) (MIT), [WhisperX](https://github.com/m-bain/whisperX) (BSD-2), [NVIDIA Parakeet TDT 0.6B v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) (CC-BY-4.0 weights), [FunASR](https://github.com/modelscope/FunASR) | Whisper weights MIT ([large-v3-turbo card](https://huggingface.co/openai/whisper-large-v3-turbo)) | WhisperX adds word-level alignment (wav2vec2) and diarization. |
| Voice activity detection | [Silero VAD](https://github.com/snakers4/silero-vad) | MIT | Under 1 ms per 30 ms chunk on one CPU thread (README). |
| Who-spoke-when | [pyannote.audio](https://github.com/pyannote/pyannote-audio) with [community-1](https://huggingface.co/pyannote/speaker-diarization-community-1) | Code MIT, weights **CC-BY-4.0, gated** (needs HF account and terms acceptance) | A paid "precision-2" tier exists. |
| Noise removal / speech enhancement | [DeepFilterNet](https://github.com/Rikorose/DeepFilterNet) (MIT/Apache-2.0), [resemble-enhance](https://github.com/resemble-ai/resemble-enhance) (MIT), [Demucs](https://github.com/adefossez/demucs) (MIT; the original Meta repo is archived) | | DeepFilterNet's CLI only accepts 48 kHz WAV. |
| Shot / scene detection | [PySceneDetect](https://github.com/Breakthrough/PySceneDetect) | BSD-3 | Deterministic: content, adaptive and threshold detectors. |
| Faces, people, objects (for reframing) | [MediaPipe](https://github.com/google-ai-edge/mediapipe) (Apache-2.0), [Ultralytics YOLO](https://github.com/ultralytics/ultralytics) (**AGPL-3.0**), [SAM 2](https://github.com/facebookresearch/sam2) (Apache-2.0), [supervision](https://github.com/roboflow/supervision) (MIT) | | |
| Reframing | Google [AutoFlip](https://research.google/blog/autoflip-an-open-source-framework-for-intelligent-video-reframing/) (built on MediaPipe) | Apache-2.0 | [Secondary] No longer maintained, and only works with OpenCV 3 ([docs mirror](https://chuoling.github.io/mediapipe/solutions/autoflip.html)). Its *design* is still instructive (see §5). |
| Language models (judgement) | [llama.cpp](https://github.com/ggml-org/llama.cpp) (MIT), [Ollama](https://github.com/ollama/ollama) (MIT), many open-weight LLMs | Varies per model | |
| Vision-language models on video | [Qwen3-VL](https://github.com/QwenLM/Qwen3-VL) (2B/4B/8B/32B dense; 8B is [Apache-2.0](https://huggingface.co/Qwen/Qwen3-VL-8B-Instruct)), SmolVLM2-Video | | llama.cpp now accepts **video** input ([multimodal.md](https://github.com/ggml-org/llama.cpp/blob/master/docs/multimodal.md)). |

## 4. Capabilities on offer

[Interpretation] Each capability below is paired with the technique that typically drives it.

| Capability | Driven by | Deterministic? |
|---|---|---|
| Silence / dead-air removal | Audio loudness threshold (auto-editor), or VAD | Yes, or a small model |
| Motionless-section removal | Frame-difference "motion" threshold (auto-editor) | Yes |
| Filler-word removal | ASR with word timestamps + a word list | Rules on top of ASR |
| Retake / bad-take removal | ASR + text similarity between takes (+ LLM judgement in video-use/Gling) | Partly |
| Text-based editing | ASR word timestamps mapped to cuts | Yes, once transcribed |
| Captions / subtitles | ASR + line-breaking rules + rendering | Mostly |
| Translation / dubbing | LLM translation + TTS | No |
| Speaker-based cuts / multicam | Diarization or per-mic loudness | Mic loudness: yes. Diarization: model. |
| Reframe to 9:16 | Face or object detection + tracking + smoothing | Model detection, deterministic camera path |
| Chapters / shot list | Shot detection (deterministic) + LLM summaries of the transcript | Mixed |
| Highlight / "viral moment" picking | LLM over the transcript (most OSS), sometimes a vision-language model | No |
| Script to rough cut | Transcript search/alignment + LLM | Mixed |
| Generative extend / effects / AI actors | Diffusion video models (cloud) | No |
| Export as editable timeline (XML/EDL) | Format writers (auto-editor supports 6 targets) | Yes |

## 5. How open-source implementations approach automated editing

[Fact] These patterns are read from the READMEs. The labelled interpretation follows.

1. **Signal-threshold pipelines (auto-editor).** Every moment in the media gets a label: `0` = cut, `1` = keep, plus higher labels for other actions such as speed changes. Labels come from simple measured signals (audio loudness in dB or %, motion %) combined with boolean logic, e.g. `--edit "(or audio:0.03 motion:0.06)"`. Margins pad each cut so the result doesn't feel choppy. The output is either a rendered file or an **edit decision file for an NLE**. ([README](https://github.com/WyattBlue/auto-editor))
2. **Transcript-first pipelines (FunClip, ClipsAI, video-use, the shorts generators).** Transcribe with word timestamps, then select or remove *text*, then map the text back to time ranges and cut with FFmpeg. video-use states this design explicitly: *"The LLM never watches the video. It reads it."* It packs all transcripts into ~12 KB of text and looks at rendered filmstrip images only "at decision points", contrasting this with "30,000 frames × 1,500 tokens = 45M tokens". Its pipeline is `Transcribe → Pack → LLM Reasons → EDL → Render → Self-Eval`. ([README](https://github.com/browser-use/video-use))
3. **LLM as the judge, the rest deterministic (OpenShorts, AI-Youtube-Shorts-Generator, FunClip "AI clip").** The LLM gets the transcript (plus scene boundaries in OpenShorts) and returns start/end times with a score. Cropping, captioning and rendering stay classic code. OpenShorts even uses an LLM to pick a per-scene layout (TRACK, GENERAL, SPLIT or SCREENCAST). ([OpenShorts](https://github.com/mutonby/openshorts))
4. **Detection + smoothing for reframing (AutoFlip, OpenShorts, ClipsAI).** Detect faces or salient objects per frame, then plan a smooth virtual camera path per shot. AutoFlip chooses between *stationary*, *panning* and *tracking* per shot, and falls back to letterboxing when it can't fit the required content. ([Google Research blog](https://research.google/blog/autoflip-an-open-source-framework-for-intelligent-video-reframing/)) ClipsAI instead follows the *current speaker*, using diarization. ([README](https://github.com/ClipsAI/clipsai))
5. **Agent + tools (video-use, OpenChatCut, Director, LAVE, ELLMPEG).** An LLM plans and calls editing tools: FFmpeg commands, timeline operations or MCP. LAVE (IUI 2024) used vision-language models to write text descriptions of footage, then a plan-and-execute agent ([arXiv:2402.10294](https://arxiv.org/abs/2402.10294)). [Secondary] ELLMPEG reports 78% command-generation accuracy for Qwen2.5 generating FFmpeg commands on edge hardware ([arXiv:2602.00028](https://arxiv.org/abs/2602.00028)).
6. **Self-verification.** video-use re-renders and inspects every cut boundary for "visual jumps, audio pops, hidden subtitles" and retries up to 3 times before showing the user anything. It also adds 30 ms audio fades at every cut. ([README](https://github.com/browser-use/video-use))

[Interpretation] What this means:
- The strongest pattern is **analyse into an intermediate edit description, then render.** The intermediate is an EDL, a timeline, labels or JSON. auto-editor, video-use and FunClip all produce something reviewable before or alongside the final video. This fits a developer-oriented engine well: the edit description is testable, diffable and exportable to an NLE.
- **Text is the cheapest way to "understand" spoken video.** Every serious open-source project routes judgement through the transcript, not through frames.
- **Small craft details matter as much as AI:** cut padding, audio fades and speaker-aware crop smoothing.

## 6. What runs locally, and what generally needs more resources or cloud services

### Comfortably local on a normal laptop/desktop (CPU or Apple Silicon)

- **Silence / motion detection, cutting, rendering, timeline export.** [Fact] auto-editor uses no ML. [Interpretation] Speed is bounded by FFmpeg decoding and encoding.
- **Voice activity detection.** [Fact] Silero VAD processes a 30 ms+ chunk in under 1 ms on one CPU thread ([README](https://github.com/snakers4/silero-vad)).
- **Shot detection.** [Fact] PySceneDetect is classic computer vision (OpenCV), with no model weights.
- **Transcription with small or medium models.**
  - [Fact] In faster-whisper's benchmark, 13 minutes of audio with the Whisper *small* model on an 8-thread Intel i7-12700K took 2m05s (whisper.cpp) or 1m42s (faster-whisper int8), and 51s with batching ([benchmark](https://github.com/SYSTRAN/faster-whisper#benchmark)).
  - [Fact] whisper.cpp runs on Apple Silicon through Metal and Core ML; the README claims a more than 3× encoder speed-up via the Neural Engine ([README](https://github.com/ggml-org/whisper.cpp)).
  - [Interpretation] Roughly real-time-or-better transcription on a CPU is achievable for small models.
- **Noise reduction.** [Fact] DeepFilterNet is designed for real-time full-band (48 kHz) speech enhancement and ships a real-time LADSPA plugin ([README](https://github.com/Rikorose/DeepFilterNet)).
- **Face detection for reframing.** [Fact] MediaPipe is designed for on-device, cross-platform use. [Fact] OpenShorts reports its full clip pipeline (transcription + LLM + face tracking + render) at "5 to 8 min per 8-min video on CPU" versus "about 50s" on its NVIDIA GPU ([README](https://github.com/mutonby/openshorts)).

### Local but heavier (a GPU or patience helps)

- **Large ASR models.** [Fact] Whisper large-v2 on an RTX 3070 Ti 8 GB took 1m03s for 13 minutes of audio, using ~4.5 GB VRAM, and 16–17s with batching ([faster-whisper benchmark](https://github.com/SYSTRAN/faster-whisper#benchmark)). WhisperX claims "70x realtime" with large-v2 on GPU, needing <8 GB of GPU memory ([README](https://github.com/m-bain/whisperX)).
- **Diarization.**
  - [Fact] pyannote community-1 reports 31–37 s of processing per hour of audio ([README benchmark](https://github.com/pyannote/pyannote-audio#benchmark)). **[Unknown]** I did not confirm what hardware those numbers were measured on.
  - [Fact] Its diarization error rate is roughly 11–47% depending on dataset; lower is better ([same table](https://github.com/pyannote/pyannote-audio#benchmark)). [Interpretation] Diarization is usable but clearly imperfect, especially on "in the wild" video (AVA-AVD 44.6%, Ego4D 46.8%).
- **Local LLMs for judgement (highlight picking, retake choice, chapter titles).** [Fact] OpenShorts and FunClip can point at a local OpenAI-compatible server (Ollama, vLLM). **[Unknown]** I found no benchmark of how well small local LLMs pick "good" moments compared with cloud models. That is a real gap.
- **Vision-language models on video.**
  - [Fact] llama.cpp now accepts video input ([docs](https://github.com/ggml-org/llama.cpp/blob/master/docs/multimodal.md)).
  - [Secondary] The Qwen3-VL technical report says the 8B model is competitive with the much larger Qwen2.5-VL-72B on its video benchmarks ([arXiv:2511.21631](https://arxiv.org/abs/2511.21631)).
  - [Interpretation] Feasible on a strong laptop for short clips or sampled frames. Too slow to "watch" hours of footage frame by frame.

### Usually cloud or impractical locally today

- **Generative video:** extending shots, AI actors, lip-sync. [Fact] OpenShorts uses fal.ai; Adobe uses Firefly cloud credits.
- **High-quality voice cloning and dubbing.** [Fact] OpenShorts and video-use use ElevenLabs. [Fact] VideoLingo supports local GPT-SoVITS and Edge TTS as alternatives ([README](https://github.com/Huanshere/VideoLingo)). [Interpretation] Local options exist, but quality and setup cost are open questions.
- **Large frontier LLMs as the editing "brain".** [Fact] Most open-source "agent" editors (video-use, Director, OpenChatCut) assume a cloud LLM or bring-your-own key.

## 7. Limitations, gaps and opportunities

### Gaps observed (each is [Fact] from the READMEs, plus [Interpretation])

1. **"Open source" ≠ "local".** Several popular open-source editors still depend on paid cloud services for their core step:
   - AI-Youtube-Shorts-Generator: LLM key required even in local mode.
   - video-use: ElevenLabs transcription.
   - OpenShorts: Gemini "required for all AI features" per its prerequisites, although a local LLM option exists for the moment picker.
   - VideoLingo: API-based LLM.
   - Director: VideoDB cloud.

   → **Opportunity:** a genuinely offline-capable pipeline, with cloud strictly optional.
2. **Mostly apps, not engines.** Most projects are Gradio or web apps, Docker stacks, or agent skills, not stable libraries with documented data formats.
   - The exceptions are auto-editor (CLI, no ML) and ClipsAI (a library, but inactive since Jan 2024).

   → **Opportunity:** a composable engine or library with a well-defined intermediate edit format.
3. **The smart part is a black box.** Moment picking is an LLM prompt; "virality" scores have no published validation. [Secondary] One review calls OpusClip's score inconsistent.

   → **Opportunity:** transparent, inspectable decisions ("cut because 1.8 s silence below −35 dB") and reproducibility.
4. **Licensing traps in the stack:**
   - Ultralytics YOLO is AGPL-3.0, and OpenShorts uses YOLOv8.
   - pyannote weights are gated and under CC-BY-4.0.
   - Parakeet weights are CC-BY-4.0.
   - Remotion's licence is not OSI-approved.
   - OpenChatCut and audapolis are AGPL.
   - FFmpeg's licence depends on build flags.

   → **Implication:** component choices constrain our own licence (see open question Q6).
5. **Language coverage is uneven.** FunClip is Mandarin-first. [Secondary] Gling is reported weak on non-English. [Assumption, from prior knowledge, not verified this session] Whisper-family models tend to omit or "clean up" filler words in their transcripts, which would directly undermine transcript-based filler removal. **This must be tested before relying on it.**
6. **Fragile installs.** [Fact] FunClip's README spends considerable space on version pinning (Python 3.12, Transformers 4.x vs 5.x, `funasr>=1.4.9`). [Interpretation] Heavy Python/ML dependency stacks are a real usability cost for a "runs on your machine" tool.
7. **Few quality benchmarks for editing itself.**
   - [Fact] Benchmarks exist for the parts: ASR (the [Open ASR Leaderboard](https://huggingface.co/blog/open-asr-leaderboard), [paper](https://arxiv.org/abs/2510.06961)), diarization (pyannote table), and query-based highlight detection ([QVHighlights / Moment-DETR](https://arxiv.org/abs/2107.09609)).
   - **[Unknown]** I found no accepted benchmark for "is this edit good?" (pacing, cut smoothness, retake choice).

   → We will likely need our own small evaluation sets.

### Where the market is crowded

[Interpretation] Long-to-short clipping (R5/R6) has many commercial products and at least four sizeable open-source projects. Competing there head-on with a new engine is hard. Its *components*, however (transcript-based selection, reframing, captions), are reusable.

## 8. Implications of local-first and open-source goals

[Interpretation, grounded in §6–7]

1. **The deterministic + ASR layer is already locally feasible.** Silence removal, transcript-based cutting, captions, shot detection and audio clean-up all have mature, permissively licensed, CPU-capable components. This directly supports the "local-first, not necessarily AI-first" principle.
2. **The hard local problem is judgement, not perception.** Choosing *which* moments, *which* take or *what* story is where projects reach for cloud LLMs. Our differentiation hinges on how well small local LLMs (or non-LLM heuristics) do this. That is currently **[Unknown]** and should be measured, not assumed.
3. **Transcript-first design keeps local costs down.** [Fact] video-use's numbers (12 KB of text vs 45M tokens of frames) show why. [Interpretation] For spoken-word footage, sending text to a local LLM is feasible where sending frames is not.
4. **Hardware tiers matter (open question Q3).** A CPU-only path is realistic for small ASR models and deterministic editing. GPU or Apple Silicon greatly speeds up large ASR, diarization and vision models. We should probably define a baseline tier and an "enhanced" tier rather than one target.
5. **Model weights carry their own licences and access gates.** "Local" can still mean "needs a Hugging Face account" (pyannote). The licence audit must cover weights, not just code.
6. **Exporting to NLEs fits "automated engine, no GUI".** auto-editor already proves the value of handing a reviewable timeline to Resolve, Premiere or Kdenlive instead of only a final MP4. Humans stay in control without us building a GUI.
7. **Prior art to reuse, not rebuild.** auto-editor (public domain) already does signal-threshold cutting very well. [Interpretation] Re-implementing it would add little. Our value is more likely in the layers it doesn't cover: transcript, speaker and retake logic; a fully offline pipeline; and an engine API.

## 9. Candidate initial use cases (not a feature decision)

[Interpretation] These are ranked by fit with the vision and by feasibility. All target **spoken-word footage**: talking heads, tutorials, screen recordings with narration, podcasts. That is where local, deterministic or ASR methods are strongest.

| # | Use case | Why useful | Relative complexity | Alignment with vision | Main risk |
|---|---|---|---|---|---|
| **A** | **Dead-air removal with an inspectable edit list** (silence/VAD-based cuts, margins, audio fades; output an EDL/timeline plus a render) | The universal "first pass" (R1). Smallest valuable end-to-end slice. | **Low** | Excellent: deterministic, CPU-only, no models (or a tiny VAD) | Already solved by auto-editor. Our version must justify itself, e.g. as the foundation the other use cases build on. |
| **B** | **Transcript-driven cleanup**: filler words, false starts, repeated takes (keep the last/best) | Addresses R2/R3, the step creators pay Gling and Descript for. Builds on A. | **Medium** (word-timestamp accuracy, filler detection, retake similarity). LLM optional for "best take". | Strong: local ASR. Rules first, local LLM only where rules fail. | ASR may hide fillers (see §7.5). Retake judgement may need an LLM. |
| **C** | **Captions/subtitles** generated locally (SRT/VTT + optional burn-in) | Universal need (R4). Easy to verify. Reuses B's transcript. | **Low–Medium** (line-breaking and styling are fiddly, not hard) | Strong: fully local, mostly deterministic | Many existing tools. Better as a building block than as a headline feature. |
| **D** | **Chapters / structure from a transcript + shot changes** (R9) | Useful for long tutorials and talks. A "light" use of a local LLM. | **Medium** | Good: tests whether a *small local LLM* is good enough. That is useful evidence for everything else. | Quality is subjective and needs an evaluation method. |
| **E** | **Long to short highlight clips with reframing** (R5/R6) | The highest-demand category. | **High** (moment selection quality, face tracking, smoothing, layouts) | Mixed: the most LLM-dependent case and a crowded market | Hard to beat existing open-source projects early. Better as a later composition of A–D plus reframing. |

**Tentative suggestion for discussion:** treat **A → B → C** as a candidate first cluster, all on one shared transcript and edit-list core. Use **D** as an early experiment to measure local-LLM judgement. Defer **E**.

**Challenge to the vision.** [Interpretation] Most of the near-term value here is *not* "AI" in the generative sense. It is signal processing plus speech recognition. Leading publicly with "AI video editing" may set expectations (generative effects, "make it viral") that a local-first engine can't meet. This sharpens open question Q2.

## 10. Conclusions

### Important findings

1. [Fact] The most common automation targets spoken-word footage: silences, fillers, retakes, captions, clips, speaker switching.
2. [Fact] Open-source implementations converge on **transcript-first** pipelines that produce an **intermediate edit description**, then render with FFmpeg.
3. [Fact] Perception components (VAD, ASR, shot detection, face detection, denoise) have mature, permissively licensed, locally runnable options with published speed numbers.
4. [Fact] Many popular "open-source" editors still require cloud APIs for their core judgement step. [Interpretation] A genuinely offline engine is a real gap.
5. [Interpretation] The decisive unknown for local-first is **how well small local models make editorial judgements**.
6. [Fact] Licences of weights and some components (AGPL YOLO, gated CC-BY pyannote, non-OSI Remotion) need careful selection.

### Knowledge gaps

- **No hands-on testing.** All speed and accuracy figures are third-party, on hardware that is not ours.
- Commercial products were researched only through search summaries and vendor pages, not used.
- Whether local ASR (Whisper, Parakeet, FunASR) reliably transcribes **filler words** with accurate timestamps is unverified. This is critical for use case B.
- There is no data on small local LLM quality for highlight, retake or chapter decisions.
- Pyannote's benchmark hardware is unconfirmed.
- There is no reliable primary data on which editing tasks consume the most creator time.
- Ollama's video-input status is unconfirmed. llama.cpp's is confirmed.

### Open questions (candidates for [open-questions.md](../open-questions.md))

1. Which **source footage** do we target first? Talking-head and tutorial footage is the strongest fit found.
2. Who exactly is the "developer" user:
   - a developer editing their own videos (tutorials, demos), or
   - a developer building tools for creators on top of our engine?

   The answer changes whether the engine's API or its CLI output quality matters more.
3. Is an **NLE-importable timeline** a first-class output, or only a rendered video?
4. Is a Hugging Face account or token acceptable as a setup step? This affects pyannote.
5. Existing Q2, Q3, Q5 and Q6 are directly sharpened by §6–8.

### Recommended next investigation

**A hands-on feasibility spike on spoken-word cleanup (use cases A + B), run on the maintainer's own machine.**

1. Answer Q3 first: what hardware is the baseline?
2. Collect 2–3 short sample videos we're allowed to use (talking head with fillers and retakes; a screen recording).
3. Run existing tools as-is (auto-editor; whisper.cpp or faster-whisper; WhisperX) and record:
   - processing speed
   - whether filler words appear in transcripts
   - word-timestamp accuracy at cut points
   - the quality of the resulting cuts

These are throwaway measurements of existing tools, not project code. They would turn the biggest assumptions in this document into evidence. In parallel, write the **technical data-flow** for that pipeline (media in → audio extraction → VAD/ASR → edit decisions → edit list → render/export), as CLAUDE.md's process requires.
