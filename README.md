# Jetson Orin Nano • Cold start to first inference

Time from power-on to first inference on a live camera frame fell from approximately 38 seconds to 5.7 seconds on the same Jetson Orin Nano and model.

![Application showing a street scene and a 6.01-second result in video mode](docs/assets/inference-result.png)

*Technical report, Figure 2. The 6.01 s reading comes from an earlier build running a video file on November 5, 2026. The measurements below use a live camera.*

## Cold-start measurements

Timing starts when the power button is pressed on a fully powered-off device and ends when the first inference result is available. The desktop and network may become available at different times.

| Configuration | Elapsed time |
| --- | ---: |
| Baseline | ≈ 38 s |
| Optimized build · run 1 | 5.745 s |
| Optimized build · run 2 | 5.631 s |

The two optimized runs averaged **5.688 s**, an estimated **85% reduction**. Two runs are insufficient to establish long-term variability.

<details>
<summary>Live camera demo and external stopwatch</summary>

<p align="center"><img src="docs/assets/desk.jpg" width="360" alt="Bench setup with a phone stopwatch"><br><img src="docs/assets/display.jpg" width="170" alt="Application timer showing 5.75 seconds"></p>

The phone stopwatch was operated manually. The second image shows a close-up of the application timer. The table uses the recorded test measurements.

</details>

---

[Ahmet Güldaş](https://github.com/guldasahmet) · Spikedge internship, 2026. This case study includes demonstration images and observations. The source code and internal design remain private.
