# Selected workflow verification

Checked on **27 November 2026**, against the saved local rendering worker. The examples use generated audio and plain synthetic video clips, with the source project unchanged.

| Check | Verified result |
| --- | --- |
| Eight-second soundtrack with two video sources | 8.000-second H.264/AAC MP4, 1280 × 720, 24 fps, 192 video frames. Full-file decode passed. |
| Trim from 2 to 5 seconds | 3.000-second H.264/AAC MP4 with 72 video frames. Full-file decode passed. |
| Missing audio file | Rejected with no output video. |
| Corrupt video file | Rejected with no output video. |
| Empty video selection | Rejected with no output video. |

The checks cover media handling, requested duration and valid export through the non-generative rendering path. Test audio and video were generated for this demonstration.

The frontend also built successfully from its saved dependency lockfile in an isolated copy. The 21 backend JavaScript modules and three Python processing entry points passed parsing checks.

The private source, full test harness and algorithm-bearing diagnostics are not distributed. The demonstration file contains only the synthetic inputs described above.
