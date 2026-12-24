# TinySummary

TinySummary writes the short summary [Lake](https://github.com/droplet-audio/lake) shows for a memory: a few words
that say what a stretch of recorded speech was about, such as "Family argues about guilt" or "Meeting notes: launch
date + budget". It runs on the computer that holds the recordings. Nothing is sent anywhere.

Model files are on the [releases page](https://github.com/droplet-audio/tinysummary/releases). A release is named
`tinysummary<version>-<number of weights>`, so `tinysummary1.0-0.7b` is version 1.0 with 0.7 billion weights.

## tinysummary1.0-0.7b

A fine-tuned [`google/flan-t5-large`](https://huggingface.co/google/flan-t5-large) (783 million weights), stored with
4- and 6-bit weights in 492 MB.

| File | Size | What it is |
|---|---|---|
| `model.gguf` | 491,960,640 bytes | the weights: GGUF with the Hugging Face T5 tensor names, Q6_K in the 91 tensors that 4 bits hurt most, Q4_K in the other 343, the rest full precision |
| `config.json` | 790 bytes | the T5 configuration |
| `tokenizer.json` | 2.4 MB | the flan-t5 tokenizer |
| `input.json` | 44 bytes | how Lake lays out the text for this model |
| `SHA256SUMS` | | checksums of the four files |

### How it is run

Lake reads the four files from one folder with its own engine, built on [candle](https://github.com/huggingface/candle)'s
quantized T5 (`crates/lake-ml/src/title_t5.rs` in the Lake repository). The file is not in llama.cpp's layout for T5.

- Input: `Title this transcript: ` followed by the words as the speech recogniser heard them, without voice labels.
  When the clip was saved with a button press, a line holding only `^` stands where the press fell; the summary then
  leans towards what was being said around it. At most 400 tokens are read.
- Output: beam search with 4 beams, at most 20 new tokens, the first beam. The token of `^` is never written.
- Speed: about 1.4 seconds a summary on four ordinary x86 cores, with no GPU.
- English only.

### How good it is

Measured on 393 clips kept sealed until the model was finished: recorded meetings (NOTSOFAR-1), everyday conversations
(Santa Barbara Corpus of Spoken American English) and videos (YODAS2), cut around a marked moment and read as a speech
recogniser heard them. No model was trained or chosen on them. The released file was run once through Lake's engine
and each summary graded on five tiers (TERRIBLE, POOR, FAIR, GOOD, EXCELLENT) by two graders, Claude Sonnet and
Claude Opus, that did not know which model wrote it. On the 370 clips that hold a moment worth a summary:

| | Clips | GOOD or better | Plainly wrong (TERRIBLE) |
|---|---|---|---|
| All | 370 | 77 / 81% | 2 / 4% |
| Meetings | 160 | 84 / 85% | 1 / 2% |
| Conversations | 139 | 70 / 77% | 4 / 6% |
| Videos | 71 | 75 / 79% | 1 / 1% |

Each pair is the Sonnet grader, then the Opus grader. On the same clips a summary written by Claude Opus grades 98 to
99%, and the same base model before these stages grades 39 to 47%. The 492 MB file grades level with its
full-precision original on the clips where both were measured.

What goes wrong: about 3 summaries in 100 are plainly wrong, most often an invented person, place or relation, and
about 1 in 6 is only fair, usually too vague or about the wrong part of the clip. Treat a summary as a label a
person can correct, not as a record of what was said.

### How it was made

1. Every weight of flan-t5-large was trained for two passes on 14,973 short passages of real speech, each paired
   with a summary written by a Claude model under a style guide and checked on samples by the maintainer.
2. A ranking stage then taught the writer half of the model to score its better candidates higher (a pairwise loss
   in the manner of BRIO, Liu et al. 2022), using graded candidate summaries for 800 further clips.
3. The weights were rounded to GGUF K-quant blocks with error-feedback rounding (GPTQ, Frantar et al. 2022) driven by
   layer statistics from training passages, and the bytes left under 500 MB were spent on 6-bit blocks for the
   tensors that 4 bits were measured to hurt most.

The speech text and the summaries used in training and testing are not published.

### Licences and sources

- The model files in the releases and everything in this repository: Apache-2.0 (see `LICENSE`).
- Base model: `google/flan-t5-large`, Apache-2.0. `tokenizer.json` is its tokenizer.
- Training text: YODAS2 (CC BY 3.0), the AMI and ICSI meeting corpora (CC BY 4.0), VoxConverse (CC BY 4.0), and
  captions of public videos and podcasts from YouTube-Commons (CC BY 4.0).
- Test text, never trained on: NOTSOFAR-1 (CC BY 4.0), the Santa Barbara Corpus of Spoken American English
  (CC BY-ND 3.0), YODAS2 (CC BY 3.0).
