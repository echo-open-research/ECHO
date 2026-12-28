# Open Research RFC: How Can AI Learn to Communicate Through Real Everyday Language?

**Subtitle:** Distributed Phatic-Layer Corpus via Everyday Memory Support and a 50% Telecom Subsidy  
**Status:** Concept / Discussion RFC (no engineering code; not an implementation plan or legal opinion)  
**Author:** EchoGrad  
**License:** CC-BY-4.0 for this document; see the accompanying license notice  
**Date:** 2026-12

> **Core claim:** Frontier models can draw on vast amounts of human writing, formal reasoning, and linguistic technique. Yet this does not guarantee social presence in live interaction. This RFC's deliberately sharp thesis is that one important remaining gap is not simply more meaning, but the **air layer**: relationship, attitude, and state carried inside unscripted everyday speech.

## 1. Thesis: Mastery of Language Is Not Mastery of Presence

In companionship, voice agents, and multi-turn social settings, AI can still misfire on timing, deference, hesitation, and emotional calibration. The proposal's hypothesis is that this gap is partly a data problem: edited writing and task-annotated dialogue make information easy to read and score, while everyday interaction depends on cues that are often normalized away or left underrepresented.

Real human interaction includes pauses, overlap, backchannels, softening, repetition, and circular banter. These can look low in propositional information while carrying high interactional value. Their meaning often depends on who speaks, how the other person responds, timing, overlap, and the relationship between speakers.

| Dimension | Social function | Observable cues |
|---|---|---|
| Attitude | Stance, tact, hedging, acknowledgment, and probing | Hedging markers, acknowledgments, vocal force, pacing |
| Relationship | Distance, hierarchy, alignment, and shared footing | Forms of address, turn allocation, topic persistence |
| State | Fatigue, excitement, tension, and cognitive load | Response latency, overlap rate, prosodic change, self-repair |

These cues are evidence for interaction, not direct measurements of a person's inner state or relationship. Their interpretation remains contextual.

For the memory product, semantic understanding is essential. For the corpus research question, **air-layer dynamics are the primary target**, with semantic content retained as context and as a secondary research track.

## 2. Potential Product Entry Point: Everyday Memory Support for Older Adults

Framing ambient speech as “street harvesting” invites immediate rejection. A more concrete product entry point is **everyday memory and memo support for older adults**: fleeting commitments, shopping items, appointments, medication reminders, and follow-ups spoken naturally during the day.

- **Product utility first:** The system aims to reduce the effort of remembering and recording. It offers candidate memos that the user can confirm, edit, ignore, review, or delete.
- **Continuous sensing as a functional requirement:** Capturing a commitment that is spoken in passing may require the device to remain capable of sensing speech while the user has enabled the feature. Local sensing, temporary analysis, permanent retention, and research use are separate questions.
- **Channel boundary:** Older-adult memory support is a product distribution and retention hypothesis. It is not a blanket license to record bystanders or a settled legal basis for ambient capture.
- **Broader extension:** If the product hypothesis holds, the same concept could extend to everyday memory summaries for a wider population. Research sharing would remain separate from access to the core assistant.

## 3. Two-Tier Architecture: On-Device Filtering, Dual-Track Outputs

The proposal combines existing technical directions. It does not choose a specific model, device, or implementation.

1. **Tier 1 — On-device processing:** With explicit user enablement, a low-latency local path uses short context windows, voice activity detection, streaming speech recognition, and semantic event extraction to identify possible memory items. Heavier end-of-day summaries could use derived local records during charging or other low-demand periods; urgent reminders cannot depend on an overnight batch. Raw audio is not a default cloud input.
2. **Tier 2 — Research export under separate consent:** Selected structured outputs may be contributed to a research service. The export is divided into two tracks:
   - **Interaction / Air-Layer Track:** Turn transitions, overlap, interruption, pause distributions, backchannel timing, and prosodic contours.
   - **Semantic / Residual Track:** Confirmed memory structures and, as an exploratory branch, high-surprisal idioms or cross-domain metaphors. High-surprisal candidates need checks for ASR errors, noise, and other artifacts before being treated as novel language.

Other people's speech may be useful context for a user's memory item or irrelevant noise. The system's task is to assess relevance locally, preserve only what the chosen purpose requires, and keep product memory separate from research export. Session-scoped role labels can support interaction analysis without making cross-session identity linkage the default.

The technical ingredients—on-device speech recognition, voice activity detection, turn and overlap analysis, intent and entity extraction, temporal normalization, reminder records, and privacy-preserving aggregation—have existing research or product precedents. The open question is how well they work together in continuous, natural, multi-party settings.

## 4. Recruitment Hypothesis: A 50% Telecom-Bill Subsidy

Instead of paying per recorded hour or per task, the proposal considers covering roughly **50% of a participant's standard mobile-communications bill** as an ongoing participation subsidy.

The recruitment hypothesis is that a modest recurring service benefit may attract people who use the product as part of ordinary life, rather than primarily as studio performers or task workers. It may support retention and produce more naturally occurring language. It may also select for people who value the subsidy more strongly. Both effects should be tested; the mechanism does not guarantee representative sampling.

Endpoint processing could reduce the need to centralize raw audio and some transcription or scrubbing work. It would move computation to user devices rather than make compute, quality control, or research governance costs disappear.

### Illustrative regional model

These are rounded modeling inputs, not verified carrier tariffs or quotes. Annual cost assumes 100,000 active nodes in each scenario.

| Benchmark language / region | Assumed monthly bill | Approx. 50% subsidy | Annual subsidy cost (100k active nodes) | Cost / effective hour (10 hr/mo) | Cost / effective hour (30 hr/mo) |
|---|---:|---:|---:|---:|---:|
| English (US / UK-style assumption) | $60 | $30 | $36.0M | $3.00 | $1.00 |
| Spanish (LatAm / Iberia blend assumption) | $20 | $10 | $12.0M | $1.00 | $0.33 |
| Japanese (Japan assumption) | ¥6,000 | ¥3,000 | ¥3.6B | ¥300 | ¥100 |

`Cost per effective hour = (nodes × monthly subsidy × 12) ÷ (nodes × effective monthly hours × 12) = monthly subsidy ÷ effective monthly hours`

The arithmetic excludes participation and retention loss, invalid or unusable content, customer support, device coverage, quality control, and governance. Comparisons with studio or crowdsourcing prices require sourced, comparable definitions of an effective hour.

## 5. Boundaries for Discussion

- **Hard exclusions:** No phone or VoIP interception, messaging-database scraping, or operating-system permission bypass.
- **User and bystander boundaries:** Explicit user enablement, a visible sensing state, and a usable pause control are part of the concept. Bystanders, minors, voiceprints, and re-identification remain unresolved governance questions.
- **Purpose boundaries:** Product use does not automatically authorize research sharing. Research export should be a separate choice, by data category and purpose.
- **Storage claims:** Local cleanup must be described according to actual platform storage behavior; no “physical erasure” guarantee is implied.
- **Scope of this RFC:** It proposes a discussion and research direction. It does not claim to settle legal questions or authorize a specific deployment.

## 6. Open Questions for Discussion

1. Do air-layer features improve conversational timing and tact, or could they produce sycophancy and filler spam?
2. Can a 50% telecom subsidy sustain participation without making the sample overly subsidy-sensitive or inviting broadcast and synthetic-audio spoofing?
3. How should a device process other people's voices temporarily for a user's memory goal while limiting identity linkage, retention, and research reuse?
4. Can the older-adult memory entry point generalize to everyday life summaries and, over time, provide a broader range of natural interaction data?

## References

- “Using smartphone technology to improve prospective memory functioning: A randomized controlled trial,” *Journal of the American Geriatrics Society*. https://doi.org/10.1111/jgs.17551
- Buschmeier et al., “ALICO: a multimodal corpus for the study of active listening,” LREC 2014. https://aclanthology.org/L14-1013/
- Reece et al., “The CANDOR corpus: Insights from a large multimodal dataset of naturalistic conversation,” *Science Advances*, 2023. https://pmc.ncbi.nlm.nih.gov/articles/PMC10065445/
- He et al., “Streaming End-to-End Speech Recognition for Mobile Devices,” ICASSP 2019. https://research.google/pubs/streaming-end-to-end-speech-recognition-for-mobile-devices/
- Lin et al., “Predicting Turn-Taking and Backchannel in Human-Machine Conversations Using Linguistic, Acoustic, and Visual Signals,” ACL 2025. https://aclanthology.org/2025.acl-long.743/

---

**Project position:** This is a concept proposal intended to invite debate, extension, and independent validation. It offers a research question, a user-value entry point, a recruitment hypothesis, and a possible combination of technical directions. Interested teams can decide what to test and how to address their own product and jurisdictional requirements.
