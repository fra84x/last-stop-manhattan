# Last Stop · Windows benchmarks

**NVIDIA GeForce RTX 5070 Laptop GPU** · 8,151 MiB · Driver 610.74 · DirectX 12 · Unreal Engine 5.9

These measurements come from a Windows Shipping build running the offline map before the language update. We used the GPU to render offscreen with frame generation disabled. The results include CPU and GPU work. Display latency is outside the measurement. Power settings, temperature, drivers and scene complexity can all affect performance.

## Five waves to the subway

At the title screen press **F7**, choose a quality setting and press **B**. The benchmark simulates player input in real time through five waves and 65 kills, ending at the subway exit. **Esc** cancels the run. Your best score stays unchanged. After the run, press **Enter** to return to graphics options. On a supported RTX card you can press **F6** to switch reconstruction methods and **B** to compare the next run. Reports are saved in `%LOCALAPPDATA%\Last Stop Manhattan\Profilo\Saved\Prove`.

The averages include quieter stretches between waves. P95 and P99 show how long it took to render 95% and 99% of frames respectively. The final column counts frames longer than 50 ms. At 60 fps each frame has a budget of 16.67 ms.

| Output | Preset | Method | Average fps | P95, ms | P99, ms | Frames over 50 ms |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| 1920 × 1200 | Ultra | DLSS Quality | 107.7 | 10.37 | 10.79 | 0 |
| 1920 × 1200 | Ultra | TSR 67% | 107.7 | 10.46 | 11.06 | 0 |
| 2560 × 1440 | Ultra | DLSS Quality | 77.2 | 14.59 | 15.19 | 0 |
| 2560 × 1440 | Ultra | TSR 67% | 82.7 | 13.65 | 14.37 | 0 |
| 2560 × 1600 | Ultra | DLSS Quality | 75.0 | 14.71 | 15.24 | 0 |
| 2560 × 1600 | Ultra | TSR 67% | 75.0 | 14.90 | 15.53 | 1 |
| 3840 × 2160 | Ultra | DLSS Performance | 50.8 | 22.17 | 23.14 | 0 |
| 1920 × 1200 | Cinema | DLSS Quality | 55.5 | 20.20 | 20.99 | 0 |

For the two 16:10 Ultra comparisons, DLSS Quality ran first and TSR followed in the same session. All other runs used separate sessions.

## Three repeatable scenes

- **Square** follows a route through Times Square with seven enemies.
- **Horde** tests the same area with 22 animated enemies.
- **Theaters** follows West 44th Street without enemies.

Each test skips 120 warm-up frames and measures the next 540. Average fps is the measured frame count divided by elapsed time. DLSS Quality and TSR 67% use the same internal pixel count. DLAA and TSR 100% render at output resolution. Test logs confirm NVIDIA NGX processed the DLSS and DLAA frames.

### Average frames per second · higher is better

| Output | Preset | Method | Internal | Square | Horde | Theaters |
| --- | --- | --- | --- | ---: | ---: | ---: |
| 1920 × 1200 | Ultra | DLSS Quality | 1280 × 800 | 110.7 | 104.1 | 129.0 |
| 1920 × 1200 | Ultra | TSR 67% | 1280 × 800 | 116.4 | 108.9 | 135.1 |
| 1920 × 1200 | Ultra | DLAA | 1920 × 1200 | 69.5 | 65.6 | 77.3 |
| 1920 × 1200 | Ultra | TSR 100% | 1920 × 1200 | 68.3 | 65.0 | 75.3 |
| 1920 × 1200 | Cinema | DLSS Quality | 1280 × 800 | 54.8 | 53.1 | 67.4 |
| 1920 × 1200 | Cinema | DLAA | 1920 × 1200 | 28.4 | 28.4 | 36.5 |
| 2560 × 1440 | Ultra | DLSS Quality | 1707 × 960 | 79.1 | 74.5 | 87.7 |
| 2560 × 1440 | Ultra | DLAA | 2560 × 1440 | 47.2 | 45.6 | 52.1 |
| 2560 × 1440 | Ultra | TSR 100% | 2560 × 1440 | 47.2 | 45.4 | 52.0 |
| 2560 × 1440 | Ultra | TSR 67% | 1707 × 960 | 85.9 | 81.2 | 97.2 |
| 2560 × 1440 | Cinema | DLSS Quality | 1707 × 960 | 37.6 | 37.1 | 47.5 |
| 2560 × 1440 | Cinema | DLAA | 2560 × 1440 | 19.4 | 19.7 | 25.0 |
| 2560 × 1600 | Ultra | DLSS Quality | 1707 × 1067 | 73.8 | 69.7 | 82.1 |
| 2560 × 1600 | Ultra | DLAA | 2560 × 1600 | 42.3 | 40.6 | 46.2 |
| 2560 × 1600 | Ultra | TSR 100% | 2560 × 1600 | 41.2 | 40.0 | 45.2 |
| 2560 × 1600 | Ultra | TSR 67% | 1707 × 1067 | 78.7 | 74.6 | 88.1 |
| 2560 × 1600 | Cinema | DLSS Quality | 1707 × 1067 | 33.8 | 33.3 | 42.3 |
| 2560 × 1600 | Cinema | DLAA | 2560 × 1600 | 17.0 | 17.3 | 21.8 |
| 3840 × 2160 | Ultra | DLSS Quality | 2560 × 1440 | 42.4 | 41.0 | 46.1 |
| 3840 × 2160 | Ultra | DLSS Balanced | 2227 × 1253 | 50.6 | 48.9 | 55.2 |
| 3840 × 2160 | Ultra | DLSS Performance | 1920 × 1080 | 54.9 | 52.8 | 59.0 |
| 3840 × 2160 | Cinema | DLSS Quality | 2560 × 1440 | 18.2 | 18.5 | 23.2 |
| 3840 × 2160 | Cinema | DLSS Balanced | 2227 × 1253 | 22.9 | 23.1 | 29.0 |
| 3840 × 2160 | Cinema | DLSS Performance | 1920 × 1080 | 27.8 | 27.3 | 33.5 |

### 95th-percentile frame time in milliseconds · lower is better

| Output | Preset | Method | Internal | Square | Horde | Theaters |
| --- | --- | --- | --- | ---: | ---: | ---: |
| 1920 × 1200 | Ultra | DLSS Quality | 1280 × 800 | 10.29 | 11.26 | 9.58 |
| 1920 × 1200 | Ultra | TSR 67% | 1280 × 800 | 10.04 | 11.09 | 9.25 |
| 1920 × 1200 | Ultra | DLAA | 1920 × 1200 | 15.69 | 16.87 | 14.65 |
| 1920 × 1200 | Ultra | TSR 100% | 1920 × 1200 | 16.16 | 17.02 | 15.17 |
| 1920 × 1200 | Cinema | DLSS Quality | 1280 × 800 | 19.88 | 20.52 | 16.66 |
| 1920 × 1200 | Cinema | DLAA | 1920 × 1200 | 38.09 | 38.83 | 29.97 |
| 2560 × 1440 | Ultra | DLSS Quality | 1707 × 960 | 14.09 | 14.94 | 13.22 |
| 2560 × 1440 | Ultra | DLAA | 2560 × 1440 | 22.95 | 23.80 | 20.94 |
| 2560 × 1440 | Ultra | TSR 100% | 2560 × 1440 | 22.90 | 23.88 | 21.08 |
| 2560 × 1440 | Ultra | TSR 67% | 1707 × 960 | 13.09 | 14.03 | 12.05 |
| 2560 × 1440 | Cinema | DLSS Quality | 1707 × 960 | 28.63 | 28.97 | 23.09 |
| 2560 × 1440 | Cinema | DLAA | 2560 × 1440 | 55.98 | 55.83 | 43.33 |
| 2560 × 1600 | Ultra | DLSS Quality | 1707 × 1067 | 15.03 | 16.12 | 14.12 |
| 2560 × 1600 | Ultra | DLAA | 2560 × 1600 | 25.66 | 26.60 | 23.60 |
| 2560 × 1600 | Ultra | TSR 100% | 2560 × 1600 | 26.59 | 27.26 | 24.19 |
| 2560 × 1600 | Ultra | TSR 67% | 1707 × 1067 | 14.28 | 14.97 | 13.20 |
| 2560 × 1600 | Cinema | DLSS Quality | 1707 × 1067 | 31.80 | 32.54 | 25.89 |
| 2560 × 1600 | Cinema | DLAA | 2560 × 1600 | 66.27 | 64.32 | 49.71 |
| 3840 × 2160 | Ultra | DLSS Quality | 2560 × 1440 | 25.44 | 26.22 | 23.47 |
| 3840 × 2160 | Ultra | DLSS Balanced | 2227 × 1253 | 21.23 | 22.12 | 19.99 |
| 3840 × 2160 | Ultra | DLSS Performance | 1920 × 1080 | 19.69 | 20.69 | 18.77 |
| 3840 × 2160 | Cinema | DLSS Quality | 2560 × 1440 | 60.23 | 59.10 | 46.69 |
| 3840 × 2160 | Cinema | DLSS Balanced | 2227 × 1253 | 47.15 | 47.62 | 38.15 |
| 3840 × 2160 | Cinema | DLSS Performance | 1920 × 1080 | 39.09 | 39.93 | 32.62 |

The city film was captured frame by frame. Its playback rate is independent of real-time game performance.
