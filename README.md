# The Missing Seconds

![A brass hourglass runs beside an arched window. An eclipse darkens the port. The camera comes back to the sand.](preview.gif)

[Watch the ten-second film](demo.mp4) · [Desk](before.png) · [Totality](example.png) · [Return](after.png) · [中文](README.zh-CN.md)

**Where should the sand be when the camera comes back?** Follow the falling thread past the ruby at the waist of the glass. The city lamps come on while the desk is out of sight.

### Run the experiment

Download the ZIP, unzip it, open **index.html** and press **Play**. The whole scene runs offline. On slower devices use the MP4 for smooth 24 fps playback.

1. Press **Eclipse** to stop at 5.00 seconds. Choose **Hold desk** to stay at that instant and see what happened inside the room.
2. Tick **Pause sand while out of view**. The upper chamber regains some sand. Switch to **Follow sky**. The same eclipse hides both histories.
3. Press **Return**. Toggle the box and use **Save PNG** for each ending. In one, the top chamber has emptied. In the other, the stream is still falling.

The control subtracts 3.8 seconds of simulated flow between 3.14 and 6.94 seconds, inside the fully hidden interval. It leaves the sun, boats and camera on film time. Sand levels come from the glass profile and an approximate volume calculation. The moving grains and eclipse timing are illustrative.

### Turn the result into a comparison

Open [Teruns Before & After Studio](https://teruns.com/before-after-studio?utm_source=github&utm_medium=eclipse_hourglass&utm_campaign=before-after-studio&utm_content=before-after-studio). Select your two endings, or use [the opening](before.png) and [the return](after.png). Choose **Side by side** and fit both images to keep the whole glass visible. The studio combines stills. The offline scene controls the passage of time.

[More motion studies](https://github.com/Haihe2026/awesome-ai-motion-examples) · [Original shot prompts and test sheet](prompts.md)

### Research connection

[StateFlow Base AR](https://huggingface.co/zjuJish/StateFlow) studies what happens outside the camera's view. The authors [released inference code](https://github.com/SihuiJi/StateFlow/commit/e6f146ceb5e6170eca6d3a8494f82a171f3cab97) on December 24, 2026 UTC, following the base weights. See the [project](https://sihuiji.github.io/StateFlow.github.io) for the research.

This is an independent Canvas animation. All frames were drawn by the code in this folder. No model was run, and the two endings demonstrate a film continuity question. They provide no measurement of model performance. Upstream code, weights and examples are excluded. Review the separate [research code license](https://github.com/SihuiJi/StateFlow/blob/main/LICENSE.md) and [weights terms](https://huggingface.co/zjuJish/StateFlow/blob/main/LICENSE) before any independent use.

[MIT license for this original study](LICENSE)
