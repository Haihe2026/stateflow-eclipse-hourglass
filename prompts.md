# What continued off camera? · 画外的时间

### Shot brief

A brass hourglass stands on a chart beside a navy curtain. A ruby pin holds the narrow waist. Fine amber sand is running into an almost empty lower bulb. Keep the compass rose to the left and a brass armillary on three books to the right. Pan right through a stone arch toward an eclipse over a coastal town. The instrument leaves the frame completely. Show little sails moving across the harbor as the sky darkens and lights appear along the quay. Let daylight return. Pan back along the same path. Recover the exact brass frame, red pin and book stack. The last grains have already fallen. Do this in a single shot.

### Counterfactual

Keep the camera path and the clock of the harbor identical. Interrupt the sand flow for 3.8 seconds while the instrument is invisible. At the return, keep a small reservoir in the top bulb and a stream below the pin. Avoid a second hourglass, a flipped instrument or a different book stack.

### 分镜提示

深蓝帘幕边，黄铜沙漏立在星图上。左边是罗盘花纹，右边三本书托着浑仪。琥珀色细沙穿过红宝石下方的窄口。镜头向右平移，沙漏完全离开画面。透过拱窗看到帆船经过港湾，日食渐深，岸边亮灯。日光恢复，沿原路回到相同机位。支柱、红宝石和书脊仍在原处，最后一粒沙已经落下。全程不切镜头。

另做一版，画外有 3.8 秒停止流沙。回望时上半球仍有沙，窄口下方还在流。保持天空、船、书和机位不变。

### Inspect a result

| When | Invariant | Variable |
| --- | --- | --- |
| 0.00 s | Four supports, one red pin | Sand concentrated above |
| 5.00 s | Same boats and moon in both sky views | Hold desk reveals different sand levels |
| 9.96 s | Same glass silhouette, chart and books | Empty top or a remaining stream |

For a separate research experiment, [the official workflow](https://github.com/SihuiJi/StateFlow#-inference) uses conditioning frames and a camera trajectory alongside text. Plan a return to the initial pose, keep the seed and reference fixed between trials, and adapt the timings to the supported manifest. Record identity drift and sand-level errors separately. A still image and text alone do not encode the trajectory. These are original direction notes, not a ready-to-run upstream manifest. The offline animation needs no weights.
