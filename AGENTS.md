# AGENTS.md - lmteavm

lmteavm is a browser application skeleton combining TeaVM-compiled Java with annotation-dispatched LMCode entries and typed host functions (todos, SVG, canvas, WebGL demos). Start with [durable-memory/index.md](durable-memory/index.md) for project context.

## Relationships

```repo-map
repo: lmctl-ai/lmteavm
depends_on: lmctl-ai/lmcode-java, lmctl-ai/lmctl # Java runtime and LMScript build compiler
# lmctl-ai/lmctl declares docs_for lmctl-ai/lmteavm in its own AGENTS.md.
```

## Layout

- `src/main/java/com/lmctl/demo/teavm/` Java demo code; `src/main/lmcode/` LMCode handler and schema.
- `src/main/webapp/` static site; `scripts/compile-lmcode.mjs` compiles LMCode; `tests/browser.mjs` browser tests.

## Build and test

Needs Java 21, Maven, Node 24.15+, `lmscript` from `@lmctl-ai/lmctl`, and `lmcode-java` installed in the local Maven repo (see `README.md` Build).

```sh
mvn clean package
npm ci && npx playwright install --with-deps chromium && npm test
```

## Rules for agents

- Output goes to `target/demo/`; never commit build output.
- Do not edit CI unless asked. No secrets in the repo.
