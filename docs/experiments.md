English | [简体中文](experiments.zh-CN.md)

# Experiments: macOS host, Linux client

Back to [the guide](../README.md). Measured in November 2026 on the hardware listed there, with [Sunshine v2026.914.233613, commit `63d35f7`](https://github.com/SunshineStream/Sunshine/releases/tag/v2026.914.233613).

## Wi-Fi and the bridge

One session of about 20 seconds each, at 2560x1600 and 60 FPS.

| Metric | Run 1: Wi-Fi | Run 2: bridge |
| --- | --- | --- |
| Average network latency | 7 ms | 1 ms |
| Frames dropped due to network jitter | 1.49% | 0.17% |
| Frames dropped by the connection | 0.00% | 0.00% |
| Average decoding time | 0.93 ms | 1.00 ms |
| Average frame queue delay | 0.54 ms | 0.10 ms |
| Average rendering time | 2.75 ms | 2.63 ms |
| Incoming frame rate | 56.26 FPS | 57.22 FPS |

## Resolution and refresh rate

After fixing the network, I tried to make the stream more responsive. The virtual displays came from BetterDisplay; 120 Hz needed its Pro trial.

All runs used the bridge and HEVC, with 1 ms network latency. "Motion" means testufo was running on the Mac. Sunshine sends fewer frames for a still screen, so **runs without motion do not show the host's limit**.

| Run | Mac display captured | Stream | Motion | Incoming FPS | Jitter drops | Decode | Queue | Render |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 3 | Built-in 2880x1800, 60 Hz | 2560x1600 @ 60 | No | 51.27 | 0.00% | 1.10 ms | 0.10 ms | 2.87 ms |
| 4 | Virtual 2880x1620 HiDPI, 60 Hz | 2880x1620 @ 120 | No | 63.84 | 0.41% | 1.16 ms | 0.12 ms | 2.97 ms |
| 5 | Virtual 2880x1620 HiDPI, 120 Hz | 2880x1620 @ 120 | No | 63.08 | 0.24% | 1.21 ms | 0.10 ms | 2.95 ms |
| 6 | Virtual 2880x1620 HiDPI, 120 Hz | 2880x1620 @ 120 | Yes | 66.92 | 0.00% | 0.77 ms | 0.15 ms | 2.67 ms |
| 7 | Virtual 2880x1620 HiDPI, 120 Hz | 1280x720 @ 120 | Yes | 90.23 | 0.73% | 0.82 ms | 0.13 ms | 1.46 ms |
| 8 | Virtual 1472x828 non-HiDPI, 120 Hz | 1472x828 @ 120 | Yes | 90.32 | 0.00% | 0.68 ms | 0.07 ms | 1.21 ms |
| 9 | Virtual 1472x828 non-HiDPI, 120 Hz | 1472x828 @ 144 | Yes | 90.27 | 0.00% | 0.82 ms | 0.09 ms | 1.30 ms |

Run 3 records a 2880x1800 capture from the built-in display. The [M1 panel's native resolution](https://support.apple.com/en-gb/111893) is 2560x1600, which was also the requested stream size. To reproduce the run, check the active macOS scaling and the dimensions reported by Sunshine on the host.

## Encoder on its own

ffmpeg with VideoToolbox on the Mac, a synthetic moving pattern, 600 frames, and Sunshine's encoder options.

| Resolution | H.264 | HEVC |
| --- | --- | --- |
| 2880x1620 | about 93 FPS | about 128 FPS |
| 1280x720 | about 335 FPS | about 500 FPS |

## What the results suggest

- **At 2880x1620, a 120 Hz virtual display felt no different from 60 Hz.** testufo confirmed 120 Hz on the Mac, but the stream delivered only about 67 FPS with motion.
- **At lower resolutions the stream levelled off at about 90 FPS**, both when a larger display was scaled to 720p and when a 1472x828 display was captured directly. Requesting 144 FPS did not raise it. All these runs used a 120 Hz virtual display.
- **Encoding alone probably does not explain the limit.** HEVC reached about 128 FPS by itself at 2880x1620. That points to screen capture, or to capture and encoding competing for resources, but I did not measure capture separately.
- **Capture is one possible limit.** The notes for this build identify [`AVCaptureScreenInput`](https://developer.apple.com/documentation/AVFoundation/AVCaptureScreenInput). Apple recommends ScreenCaptureKit. These runs did not measure late frames in the capture process.
- **Encoder settings.** `vt_realtime` made no difference in the benchmark. The observation that this build parsed `vt_coder` without passing it to the encoder needs a separate check of the active encoder options.

I went back to the built-in display at 2560x1600 and 60 FPS. Text clarity mattered more than the extra responsiveness.

## Limits of these tests

- One pair of machines, one Sunshine build, short runs, no repeats.
- No 60 Hz run with motion, so there is no strict 60 Hz and 120 Hz comparison.
- Responsiveness is my impression. End-to-end latency was not measured.
- Frame rate is throughput; it does not give the delay of each frame.

## Other notes

- Forcing H.264 at 2880x1620 gave a broken picture.
- On this Mac, reconnecting a BetterDisplay virtual screen changed its display ID. Check the ID against Sunshine's `output_name` after reconnecting on your system.

## Not tried yet

- Streaming the built-in 60 Hz display at a lower resolution, such as 1920x1200.
- Comparing `AVCaptureScreenInput` with ScreenCaptureKit in a small test program.
- Measuring end-to-end latency with a slow-motion camera.
