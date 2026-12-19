# Workshop Presenter · E

**ID:** `workshop-presenter-e` · **Status:** Released · **Language:** English

An upbeat presenter with enough restraint to tell a story. Built for the [AI Design Workshop case study](https://farmkade.com/workshop.html). The rejected takes are a useful caution: slowing the whole read or directing the headings separately made them sound unnatural.

[Listen to the 14-second MP3 excerpt](sample.mp3) · synthetic narration output, not a reference recording.

## Recipe

- Engine: VoxCPM2 via VoxGen 0.7.67 (local Windows/Vulkan run).
- Model files: VoxCPM2 BaseLM Q8_0 and Acoustic F16. Render at 10 CFM steps, speed 100, pitch 0.
- Conditioning: ultimate continuation mode with a reference plus a calmer prior paragraph and its transcript. The reference and continuation audio are withheld.
- Use a conversational read in the body and the headings. Add silence before and after headings in the edit. Keep the energy, but don't read every line like it ends in an exclamation point.
- Audition one heading, the passage immediately after it, and a more animated paragraph. Listen for pacing and whether the voice still sounds like the same person.

[Hear the released narration](https://farmkade.com/workshop.html). This card documents the method, not an exact identity clone or a distributable preset.
