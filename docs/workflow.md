# Voice production and release

1. **Cast on a small passage.** Use a neutral sentence, a lively sentence, and one tricky transition. For game cues, test a short name and a score rather than an article excerpt.
2. **Log the recipe.** Record an ID, version, engine/runtime, model variants, generation settings, performance direction, and conditioning method. Note which inputs are deliberately withheld. Record the seed if a render needs to be repeated.
3. **Listen in context.** Compare at the same volume. Check pronunciation, starts and stops, harshness, heading pauses and consistency. For a live cue, measure first audio separately from time until playback.
4. **Approve a sample.** Export a short clip of generated output only. Keep a link to the finished project when it's already public. Before publishing, verify consent and reuse terms for any contributing audio. Don't add confidential text, recordings of real people, unpublished project output, binary model files, or machine paths.
5. **Update the catalog.** Add one card under `voices/<slug>/README.md`, update `catalog.json`, and link it from the root README. Use stable IDs and record changes on the card. Do not silently replace a released voice with a different one.

## Starting a voice card

Include: stable ID and revision; language and performance direction; engine and model; settings and conditioning mode; sample and intended use; known caveats; source and publication status. If inputs aren't public, mark the recipe as a guide, not as an exact reproduction kit.

## VoxGen replay checklist

For the two currently released narrators, start with the recorded runtime and model variants on their cards. The shared settings are `--mode normal --cfm-steps 10 --speed 100 --pitch 0`. Pass the new line with `--text`, choose and log a `--seed`, and set `--output-wav` to an audition file. Set the CPU/GPU selection for your installed build instead of assuming the original hardware.

| Preset | Conditioning options to pair with the shared settings |
| --- | --- |
| Arcade Storyteller B | `--clone-mode reference --reference-wav <authorized-reference.wav> --control <direction>` |
| Workshop Presenter E | `--clone-mode ultimate --reference-wav <authorized-reference.wav> --prompt-wav <continuation.wav> --prompt-text <exact-continuation-transcript>` |

Render the same short script for each audition. Use an original or licensed synthetic reference you can document; a different reference produces a different voice. Export the individual lines first, then assemble them and add heading pauses as needed. Keep original audition assets outside this repository and copy in only the chosen public MP3.
