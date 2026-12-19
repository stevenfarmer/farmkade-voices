# Tools and setup

## VoxCPM2 + VoxGen: the released narrator voices

[VoxCPM2 (OpenBMB)](https://github.com/OpenBMB/VoxCPM) is the speech model. [VoxGen](https://github.com/NullMagic2/VoxGen) is the local inference application we used to run it over Vulkan on Windows. They're not two competing voices: one models the speech, the other runs the model.

The two published narrator cards use **VoxGen 0.7.67**, the **VoxCPM2 BaseLM Q8_0** file, and the **Acoustic F16** file. Start with the [VoxGen releases](https://github.com/NullMagic2/VoxGen/releases) and [the matching GGUF distribution](https://huggingface.co/DennisHuang648/VoxCPM2-GGUF). Check the upstream instructions for your platform and keep the two model variants recorded together. No model weights or binaries are bundled here.

Use reference mode when you want acting directions to shape a familiar voice, or continuation mode when an authorized clip of the desired performance gives you a better starting point. See the [tested parameters](workflow.md#voxgen-replay-checklist) and each voice card for what we actually used. The source WAVs are not public.

## Chatterbox Turbo: separately tested, not on these samples

[Resemble AI's Chatterbox](https://github.com/resemble-ai/chatterbox) is a separate speech engine. We tested **Chatterbox Turbo** in a separate setup; it did not make either narrator in this catalog. Turbo is the English-oriented variant with optional performance tags. For a clean first run, use the [official Turbo example](https://github.com/resemble-ai/chatterbox/blob/master/example_tts_turbo.py) and its default voice. Then audition a short neutral line and one expressive line at the same playback level. Add an authorized reference only if you need a particular voice. Confirm runtime/device support from the upstream project rather than assuming it matches VoxGen.

If a future card uses Chatterbox, record the exact variant, runtime, sample rate, reference policy and any tags used. Don't use a VoxGen recipe to reproduce a Chatterbox voice.

## Audio finishing

- **FFmpeg / ffprobe:** The two public MP3s are 14-second excerpts from already-released synthetic narration, with inherited metadata stripped. The files are mono previews, not generation inputs.
- **Faster Whisper:** Used locally as a transcript check during the website narration workflow. It doesn't generate the voice. Listen to the selected clip as well, especially for names and odd pauses.

Use the upstream projects' licenses and instructions for their software and model weights; this repository does not grant permission to reuse a recording or imitate a real person.
