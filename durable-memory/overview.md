# Overview

lmteavm is a browser application skeleton that uses TeaVM-compiled Java to run annotation-dispatched LMCode handlers with typed host functions. The demo covers JSON todos, SVG, 2D canvas, WebGL, animation, hydration, and data-driven drawing.

- [Java sources](../src/main/java/com/lmctl/demo/teavm/) implement browser behavior and register host callbacks.
- [LMCode sources](../src/main/lmcode/) define the handlers and their schema.
- [Web assets](../src/main/webapp/) contain the demo page, boot script, styles, and example JSON.
- [Browser tests](../tests/browser.mjs) exercise the generated site in Chromium. Maven writes that site to `target/demo/` by default.
