# SA Voice Naturalness Lab

A small, independent experiment: **can simple delivery changes make an AI-generated advertising line sound more natural to South African listeners?**

**Short answer so far:** not convincingly. The changes to speed, pitch variation and punctuation produced small or unconfirmed differences.

## Setup

- **Script:** “Tastic Rice! Get yours today for just twenty-nine rand ninety-nine.” The brand name is used only as test text; this project is not affiliated with it.
- **AI voice:** [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M), voice `bm_george` (British English).
- **Human references:** my own voice, one flat reading and one advert-style reading.
- **Tools:** Python, Google Colab (runtime 2026.07, Python 3.12), Librosa, Parselmouth/Praat, pyloudnorm.

“Tastic” was mispronounced at first and was fixed with a phoneme override.

## Method

Clips are converted to mono and loudness-normalised. The notebook measures pitch (F0), pitch spread in semitones, energy variation, pauses and speaking rate.

Two measurement problems were found by checking plots against the audio:

1. A short noise before speech was counted as the start, creating a false pause. Isolated noises are now trimmed.
2. The pitch tracker reported jumps to about double the real pitch. Setting a pitch ceiling per clip removed them and lowered the flat reading’s spread from 3.4 to 2.7 semitones. A few low values remain.

## Measurements

| Clip | Mean pitch (Hz) | Pitch spread (semitones) | Words per second |
|---|---|---|---|
| Human, flat | 114 | 2.7 | 2.6 |
| Human, advert | 192 | 4.8 | 2.7 |
| Kokoro, neutral | 141 | 3.6 | 3.0 |
| Kokoro, speed 0.9 | 141 | 3.6 | 2.7 |

## Versions tested

| Version | Change from neutral |
|---|---|
| A: neutral | None |
| B: slower | Speed 0.9 |
| C: wider | Pitch variation scaled by 1.3 (with a factor 1.0 resynthesis control) |
| D: comma | “Rice!” changed to “Rice,” |

## Listening results

**Self-test (3 shuffled rounds, names hidden).** The wider-pitch clip ranked most natural in all three, and the slower clip least natural in all three. “Tastic” sounded unnatural when slowed. I made the clips and know them well, so this is weak evidence.

**Other listeners (8), neutral vs wider.** Six chose clip B, one heard no difference but leaned to B, and one heard no difference. In the recorded reveal, B was the neutral clip. Playback order was not controlled or fully recorded, so this is **inconclusive**. It does not confirm the self-test.

**Version D** sounded much the same as neutral in my own listening.

## Limitations

- One script, one AI voice, and one take of each human reading.
- Kokoro offers British and American English here, not South African. Accent was not tested.
- Very few listeners, no controlled playback order, and no statistical analysis.
- Acoustic measurements describe delivery. They do not measure naturalness.

## What I learned

Matching a number, such as speaking rate, did not make the voice sound noticeably more like a person. Listening tests need controlled, recorded playback order from the start.

## Next steps

- Repeat the A/B test with balanced order and more listeners.
- Compare other voices or models.
- Investigate South African speech data and fine-tuning, checking licences and speaker consent first.

## Running it

Open `sa_voice_lab_01_analysis.ipynb` in Colab, set **Runtime version** to 2026.07, supply your own `flat.aac` and `advert.aac` in Google Drive, update the folder path, and run the cells. My recordings are not included in the repository files.