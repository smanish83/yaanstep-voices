# Yaanstep voices

Offline read-aloud voices for Yaanstep apps (first user: Yaanstep Diya on Android). These are Piper text-to-speech voices from the rhasspy/piper-voices collection, converted to the sherpa-onnx format (model metadata added, tokens.txt written). The sound itself is not changed.

**Status: draft.** The licence notes below were read from each voice's model card. They have NOT been reviewed by a lawyer or yet by the Yaanstep team's legal reviewer. Do not rely on them as legal advice.

## Files (in the voices/ folder)

| File | Voice | Language | Source data | Licence of the data |
|---|---|---|---|---|
| vits-piper-en_US-ljspeech-medium.tar.bz2 | ljspeech (female) | English (US) | LJ Speech, Keith Ito | Public domain |
| vits-piper-en_US-joe-medium.tar.bz2 | joe (male) | English (US) | OHF-Voice voice datasets | CC0 |
| vits-piper-mr_IN-google-medium.tar.bz2 | google (use speaker 0) | Marathi | Google, OpenSLR 64 | CC BY-SA 4.0 |
| vits-piper-gu_IN-google-medium.tar.bz2 | google (use speaker 0, female) | Gujarati | Google, OpenSLR 78 | CC BY-SA 4.0 |
| vits-piper-ne_NP-google-medium.tar.bz2 | google (default speaker) | Nepali | Google, OpenSLR 43 | CC BY-SA 4.0 |
| espeak-ng-data.tar.bz2 | pronunciation rules data used by all voices | n/a | eSpeak NG | GPL-3.0 (see below) |
| SHA256SUMS.txt | checksums for the files above | | | |

Not published yet: the Hindi voice (rohan, IIT Madras data). Its licence text has not been read.

## Credits

- Voices: Piper voices by Michael Hansen and contributors (rhasspy/piper-voices on Hugging Face).
- Marathi, Gujarati and Nepali audio data: Google, released through OpenSLR under CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/). The converted files in this repository are an adaptation of that work and are shared under the same licence, CC BY-SA 4.0. Changes made: ONNX metadata added and token list written; no retraining.
- English: LJ Speech by Keith Ito (public domain); joe from OHF-Voice voice datasets (CC0).
- Conversion method and runtime: sherpa-onnx by the k2-fsa project (Apache-2.0).

## eSpeak NG note

The voices turn text into sounds using eSpeak NG rules (espeak-ng-data). eSpeak NG is licensed GPL-3.0-or-later (https://github.com/espeak-ng/espeak-ng). The archive espeak-ng-data.tar.bz2 is the unmodified data file published by the sherpa-onnx project and is provided under that licence. Whether and how this affects an app that uses it is an open question for the Yaanstep team (tracked in Jira SCRUM-556).

## Checksums

Run `sha256sum -c SHA256SUMS.txt` next to the downloaded files (the list gives file names without the voices/ folder).
