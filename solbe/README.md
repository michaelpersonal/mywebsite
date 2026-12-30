# SOLBE portrait demo

Open [the viewer](https://michaelguo.vercel.app/solbe/) and tap a subject to refocus. The self-contained HTML includes both photographs, precomputed relative depth and RGB point spread functions. Its JavaScript and CSS are inline and unminified.

The browser CPU compositor adapts the signed defocus calculation from [SOLBE](https://github.com/shibten/SOLBE/tree/b31b50751315f80ea27cdf6d2e20b26a7535521b) and uses its ray-traced center-field optical data. It uses a 3 m portrait anchor and approximate depth-dependent blur. The native Metal renderer is outside this demo. Depth maps were generated locally using [Depth Anything V2 Small](https://huggingface.co/onnx-community/depth-anything-v2-small). No model weights are served.

The viewer code is under [GPLv3](LICENSE.txt). Photographs are excluded from the code license.
