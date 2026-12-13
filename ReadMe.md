## Wake Word Recognition for People Who Stutter Using a Disfluency-Aware Decoder
A "Hey Google" wake-word detector built for people who stutter. It accepts the phrase when it is said with silent blocks, prolongations, repetitions or restarts, and rejects other speech, near-miss words such as "Hey Goggle", other wake words and household noise.

## About
<!--Detailed Description about the project-->
Voice assistants start listening only after a fixed wake phrase. Detectors trained on fluent speech expect "Hey Google" as one short, unbroken sound, so they often miss it when the speaker blocks, stretches a sound or repeats part of a word. If such a detector is made loose enough to accept stuttered attempts, it starts waking on phrases that only sound similar. A missed wake phrase is also a silent failure: nothing appears on the screen, and the only remedy is to try again.

This project handles the stutter inside the detector instead of hoping the model learns every form of it from examples. Two frame models label every 10 ms of audio as background, "hey", "goo", "gle" or other speech. A grammar-constrained decoder then searches for the phrase while allowing each word to repeat and allowing pauses and restarts at a cost, so an interrupted attempt such as "Hey, Goo... Goo-Google" is scored as one attempt. A gradient-boosted tree verifier scores the decoded path, and a two-check live rule makes the final decision. Each decision also reports the blocks, repetitions and prolongations that were found.

The detector runs as a small web application: open the page, press Start and say the phrase.

## Features
<!--List the features of the project as shown below-->
- Grammar-constrained Viterbi decoder that treats repeated, interrupted and restarted words as one attempt.
- Two frame models whose outputs are averaged: a CRNN on PCEN log-mel features and a bidirectional GRU on the openWakeWord speech embedding.
- Gradient-boosted tree verifier on 25 features of the decoded path, plus a second verifier for long attempts that combine several stutter types.
- Two-check live rule: the phrase must be found on two consecutive checks and be followed by a 0.3 s pause, so the speaker is not cut off in the middle of a block.
- Reports the stutter events (block, repetition, prolongation) with their times for every decision.
- Training data aimed at the failure modes: relabelled near-miss words, household noise at 0–25 dB, and false triggers mined from the live loop.
- Threshold fixed in advance by a false-accept budget (at most one false accept per hour of calibration audio).
- Runs in real time on a laptop CPU; no GPU needed.
- Web interface and HTTP API (`POST /api/detect`).

## Requirements
<!--List the requirements of the project as shown below-->
* Operating System: 64-bit Windows 10/11, Linux or macOS.
* Development Environment: Python 3.10 or later (tested with 3.13 and 3.14).
* Deep Learning Framework: PyTorch (CPU build is enough) for the frame models.
* Machine Learning and Signal Processing: NumPy, SciPy and scikit-learn.
* Model Runtime: ONNX Runtime for the pretrained openWakeWord melspectrogram and embedding models.
* Web Application: Flask, served with Waitress.
* Audio: FFmpeg on the `PATH` for formats other than WAV.
* Version Control: Git.
* IDE: VS Code or any Python IDE.
* All Python dependencies are listed in `requirements.txt`.

## How to Run
Windows (Command Prompt), from the project folder:

```
python -m venv .venv && .venv\Scripts\python -m pip install -r requirements.txt && .venv\Scripts\python run.py check && .venv\Scripts\python -m waitress --host=127.0.0.1 --port=8000 --threads=8 --call server.app:create_app
```

Then open http://127.0.0.1:8000 in Chrome, Edge or Firefox, allow the microphone and say "Hey Google". `python run.py -h` lists the command-line tools (single-file detection, evaluation, tests).

## System Architecture
<!--Embed the system architecture diagram as shown below-->

![Detection flow from the browser through the server and back](docs/images/system-flow.png)

The browser sends the last 6 s of microphone audio every 0.7 s. The frame models label the audio, the grammar decoder finds the best path through "Hey", "Goo" and "gle", a unit gate checks that each unit was heard, the verifier scores the path, and the live rule accepts the phrase.

![Training pipeline from data sources to the final test](docs/images/training-pipeline.png)

## Output

<!--Embed the Output picture at respective places as shown below as shown below-->
#### Output1 - Listen page after a stuttered "Hey Google" was accepted

![Listen page after a stuttered "Hey Google" was accepted](docs/images/listen-page.png)

#### Output2 - Recall against false accepts per hour for the full system and four simpler variants

![Recall at 10 dB against false accepts per hour for the full system and four variants](docs/images/tradeoff-curve.png)

Results at the threshold fixed before testing (0.91), replayed through the same live rule the application uses:

| Test | Result |
|---|---|
| 10 speakers who stutter, not used in training, quiet room | 10 of 10 accepted |
| Same speakers in held-out household noise, 10 dB / 5 dB SNR | 8 of 10 / 8 of 10 accepted |
| "Hey Siri" and "Alexa" from the same speakers | 0 of 20 accepted |
| False accepts on 4.9 hours of held-out audio | 2 (0.41 per hour) |
| AUC against 4,622 held-out negatives | 0.994 |
| AUC against near-miss words only | 0.962 |

With only 10 unseen speakers the confidence intervals are wide (8 of 10 has a 95 % interval of 49–94 %).

## Results and Impact
<!--Give the results and impact as shown below-->
The detector woke for all 10 unseen speakers who stutter in quiet and for 8 of 10 in held-out household noise at 10 dB, at 0.41 false accepts per hour of held-out audio, with the threshold fixed before testing. Compared with four simpler variants calibrated by the same rule, the full system separated near-miss words best (AUC 0.962 against 0.888–0.895). A noise-suppression front end was also tried and lowered accuracy, so the final system uses unprocessed audio.

Wake words are the first step of every spoken request, and a missed wake word locks the user out of everything that follows. By handling blocks, repetitions and restarts in the decoder itself, this project makes voice assistants more usable for people who stutter, and its decoder can be reused for another wake phrase or language (for example Tamil or Indian English) by training new unit models.

Limitations: the unseen-speaker test is small and all stuttered recordings come from one association; the recordings were replayed rather than captured in a room; only "Hey Google" in English is supported; fast fluent speech is often missed; and the detector has not been tested on phones or smart speakers. The trained models are for research and non-commercial use only, because several training datasets allow only non-commercial use.

## Articles published / References
1. Pavai D, Rajalakshmi P, Poojasree B and Sanjana R, "Wake Word Recognition for People Who Stutter Using a Disfluency-Aware Decoder", manuscript submitted for publication, 2026.
2. C. Lea, Z. Huang, J. Narain, L. Tooley, D. Yee, D. T. Tran, P. Georgiou, J. Bigham, and L. Findlater, "From user perceptions to technical improvement: Enabling people who stutter to better use speech recognition," in Proc. CHI, 2023.
3. V. Mitra et al., "Analysis and tuning of a voice assistant system for dysfluent speech," in Proc. Interspeech, 2021.
4. M. Gao et al., "Summary of low-resource dysarthria wake-up word spotting challenge," in Proc. IEEE SLT, 2024, pp. 592–599.
5. C. Lea, V. Mitra, A. Joshi, S. Kajarekar, and J. P. Bigham, "SEP-28k: A dataset for stuttering event detection from podcasts with people who stutter," in Proc. IEEE ICASSP, 2021, pp. 6798–6802.
6. D. Scripka, "openWakeWord: An open-source audio wake word detection framework," GitHub repository, release v0.5.1.

## License
The source code is released under the GNU General Public License v3.0 (see `LICENSE`). The trained models in `models/` are for research and non-commercial use only, because several of the datasets used to train them (SEP-28k, ESC-50, the Qualcomm Keyword Speech Dataset) allow only non-commercial use. The openWakeWord files in `pretrained/` keep their Apache 2.0 licence. Audio data is not included in this repository.
