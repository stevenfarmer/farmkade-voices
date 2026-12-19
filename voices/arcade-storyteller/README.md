# Arcade Storyteller · B

**ID:** `arcade-storyteller-b` · **Status:** Released · **Language:** American English

A warm, grainy baritone, lightly amused, like a friend telling a story. Built for the [Living Arcade case study](https://farmkade.com/arcade.html), where momentum matters more than a big announcer delivery.

[Listen to the 14-second MP3 excerpt](sample.mp3) · synthetic narration output, not a reference recording.

## Recipe

- Engine: VoxCPM2 via VoxGen 0.7.67 (local Windows/Vulkan run).
- Model files: VoxCPM2 BaseLM Q8_0 and Acoustic F16. Render at 10 CFM steps, speed 100, pitch 0.
- Conditioning: reference mode with an original reference withheld from this repo.
- Direction: “A friend telling a personal story, lightly amused, natural momentum and a smile in the voice. Speak the title and heading plainly.” Add the pause around the heading in the edit, not with a dramatic voice prompt.
- For a new cut, audition the opening and the most conversational sentence first. The original “Hell, could we make something better?” take is a useful delivery benchmark.

[Hear the released narration](https://farmkade.com/arcade.html). This card documents the method, not an exact identity clone or a distributable preset.
