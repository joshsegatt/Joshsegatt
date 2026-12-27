<a href="https://joshsegatt.com"><img src="./assets/segatt-frames.svg" width="100%" alt="Josh Segatt — Software Engineer"></a>

I’m **Josh Segatt**, creator of [**FramesUI**](https://github.com/joshsegatt/FramesUI) and [**SeniorOS**](https://github.com/joshsegatt/SeniorOS). I build open source tools for filmmakers working on local GPUs and developers working with coding agents.

Co-founder at [SG Tecnologia e Automações](https://github.com/sg-tecnologia-automacoes) · [Client work](https://joshsegatt.com) · [Email me](mailto:josuesegatofilho@gmail.com)

### [FramesUI](https://github.com/joshsegatt/FramesUI) · Local AI studio for images and video

Keeping a character recognizable across shots is one of the hardest parts of making a film with AI. In FramesUI, you approve a character sheet once. A local vision model checks each opening frame against it. For a continuous take, the next shot starts on the previous shot’s final frame.

[**Download for Windows or Linux**](https://github.com/joshsegatt/FramesUI/releases/latest) · [Studio guide](https://github.com/joshsegatt/FramesUI/blob/main/site/guide/director.md) · [Shot sequencing code](https://github.com/joshsegatt/FramesUI/blob/main/src/engine/director.mjs)

<details>
<summary>View screenshot · Image generation on a 16 GB GPU</summary>

<a href="https://github.com/joshsegatt/FramesUI"><img src="https://raw.githubusercontent.com/joshsegatt/FramesUI/main/site/public/media/en/result.jpg" width="100%" alt="FramesUI showing a fox in a snowy forest, the generation settings and the model’s memory requirements."></a>

</details>

### [SeniorOS](https://github.com/joshsegatt/SeniorOS) · Skills and plugins for coding agents

I test agents on bugs that surface in one module and start in another. In one test, a kiosk can’t find a guest because a sync service stores the name in a different Unicode form. The debugging skill guides the agent back to the code that wrote the name.

When Claude Code tries to stop, the plugin runs the project’s checks and sends any failed checks back to the agent with their output.

[**Install SeniorOS**](https://github.com/joshsegatt/SeniorOS#install) · [Debugging skill](https://github.com/joshsegatt/SeniorOS/blob/main/skills/senior-debugging/SKILL.md) · [Claude Code hook](https://github.com/joshsegatt/SeniorOS/blob/main/adapters/claude-code/hooks/stop-gate.mjs) · [Benchmarks and limitations](https://github.com/joshsegatt/SeniorOS/tree/main/evals/bench)

### More open source work

- [**Frames Engine**](https://github.com/joshsegatt/frames-engine) — The ComfyUI fork that powers FramesUI.
- [**Segatt Lab**](https://github.com/joshsegatt/Segatt-Lab) — Windows tuning with a live view of each setting and one-click undo.
- [**Sable**](https://github.com/joshsegatt/Sable-Overlay-Gamer) — A Rust and Tauri overlay for tracking frame times and GPU load in games.
- [**BatteryLife**](https://github.com/joshsegatt/BatteryLife) — A Windows 11 tray app that shows which wireless devices need charging.
