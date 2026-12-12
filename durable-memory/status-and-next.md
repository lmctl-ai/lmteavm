# Status and next steps

The repository contains the demo source and a GitHub Actions workflow for building it and running browser integration tests. The result of the latest CI run is unknown.

- [Browser assertions](../tests/browser.mjs) cover all seven modes, including WebGL pixels, animation controls, JSON loading, hydration, clipboard behavior, and browser errors.
- For changes to handlers or host functions, update the schema and Java callbacks together as needed, then rebuild and run the browser suite.
- The browser suite serves `target/demo/`. When using Maven's `demo.output` override, also generate the default output before running the suite.
