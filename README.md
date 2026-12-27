<a href="https://joshsegatt.com"><img src="./assets/segatt-frames.svg" width="100%" alt="Josh Segatt — Software Engineer"></a>

I build [**FramesUI**](https://github.com/joshsegatt/FramesUI), a desktop studio for generating images and video on your own GPU, and [**SeniorOS**](https://github.com/joshsegatt/SeniorOS), a set of skills and plugins for coding agents.

Co-founder at [SG Tecnologia e Automações](https://github.com/sg-tecnologia-automacoes) · [Portfolio](https://joshsegatt.com) · [Email](mailto:josuesegatofilho@gmail.com)

### [FramesUI](https://github.com/joshsegatt/FramesUI) · Keeping a character consistent across shots

One of the hardest parts of making a film with AI is getting the same person back in the next shot. In Studio, you approve a character sheet once. A local vision model checks each opening frame against it. When you link two shots as a continuous take, the second starts on the last frame of the first.

[**Download the beta**](https://github.com/joshsegatt/FramesUI/releases/latest) · [Studio guide](https://joshsegatt.github.io/FramesUI/guide/director) · [Shot sequencing and frame checks](https://github.com/joshsegatt/FramesUI/blob/main/src/engine/director.mjs)

<details>
<summary>View screenshot · Image generation on a 16 GB GPU</summary>

<a href="https://github.com/joshsegatt/FramesUI"><img src="https://raw.githubusercontent.com/joshsegatt/FramesUI/main/site/public/media/en/result.jpg" width="100%" alt="FramesUI showing a fox in a snowy forest, the generation settings and the model’s memory requirements."></a>

</details>

### [SeniorOS](https://github.com/joshsegatt/SeniorOS) · Testing a fix before the agent stops

I test coding agents on bugs where the symptom appears in one module and the cause lives in another. In one case, a check-in kiosk can’t find a guest because a sync service stores the same name in a different Unicode form.

The debugging skill tells the agent to trace where the data first went wrong. When Claude Code tries to stop, the plugin runs the project’s checks and sends failures back to the agent with the actual output.

[**Install SeniorOS**](https://github.com/joshsegatt/SeniorOS#install) · [Debugging skill](https://github.com/joshsegatt/SeniorOS/blob/main/skills/senior-debugging/SKILL.md) · [Claude Code hook](https://github.com/joshsegatt/SeniorOS/blob/main/adapters/claude-code/hooks/stop-gate.mjs) · [Benchmark and limitations](https://github.com/joshsegatt/SeniorOS/tree/main/evals/bench)
