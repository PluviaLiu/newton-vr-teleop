# newton-vr-teleop

WebXR teleoperation examples for the [Newton physics engine](https://github.com/newton-physics/newton).

Interact with Newton simulations using your hands, tracked from any WebXR-capable headset browser (e.g. a Meta Quest):

- **hand poses** drive sphere proxies whose velocity is set every substep, so they physically push and drag a cloth sheet draped over a table,
- **the head pose** drives the viewer camera.

![demo](demo.jpg)

The pose bridge is **dependency-free**: a small Python-stdlib HTTP server serves a self-contained WebXR client page and receives head/hand poses as JSON. No websockets, no OpenXR bindings.

## Install

```bash
pip install .
```

(Requires [newton](https://pypi.org/project/newton/) with its `examples` extra, which this package pulls in automatically.)

## Run

```bash
# desktop: deterministic procedural hands + mouse fallback in the client page
newton-vr-cloth

# standalone headset: WebXR needs a secure context, so use adb + localhost
newton-vr-cloth --vr-host 0.0.0.0
adb reverse tcp:8091 tcp:8091   # then open http://localhost:8091/ in the headset browser
```

Without a headset the example runs deterministic procedural hand motion, and the served client page offers a mouse-driven fallback. Sessions can be recorded and replayed:

```bash
newton-vr-cloth --record session.npz
newton-vr-cloth --replay session.npz
```

## Test

```bash
python -m newton_vr_teleop.cloth_teleop --test --quiet --viewer null --width 20 --height 20 --num-frames 60
```

The test asserts that the hand proxies genuinely contact the cloth (reading the solver's own soft-contact records) and drag it laterally.

## Notes

- Newton's model space is Z-up; WebXR poses are converted from the Y-up client frame (`--xr-origin` offsets the tracked user).
- Stale client poses expire after one second, resuming the procedural choreography.
- Origin story: this began as [newton-physics/newton#4941](https://github.com/newton-physics/newton/pull/4941), which the maintainers kindly redirected here — the example is WebXR client + bridge rather than core Newton functionality.

## License

Apache-2.0. The example scaffolding is derived from Newton's example suite.
