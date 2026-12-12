# Build and test

The [README](../README.md) and [CI workflow](../.github/workflows/ci.yml) specify Java 21, Maven, Node 24.15 or newer, the published LMScript compiler, and a locally installed LMCode Java runtime.

From the application checkout, use the versions documented for the build:

```sh
git clone https://github.com/lmctl-ai/lmcode-java.git
(cd lmcode-java && mvn -DskipTests install)
npm install --prefix compiler @lmctl-ai/lmctl@0.2.482
export PATH="$PWD/compiler/node_modules/.bin:$PATH"
export LMCODE_COMPILER_MODULE="$PWD/compiler/node_modules/@lmctl-ai/lmctl/dist/dsl.js"
mvn clean package
```

The runtime checkout should match the version declared in [pom.xml](../pom.xml). After Maven generates `target/demo/`, install the browser dependencies and run the integration tests:

```sh
npm ci
npx playwright install --with-deps chromium
npm test
```

Set `PLAYWRIGHT_CHROMIUM_EXECUTABLE` to use an existing Chromium binary. The commands were checked against the repository. Local execution remains unverified because Java was unavailable during this documentation update.
