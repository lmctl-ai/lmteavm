# Compiler and runtime integration

Maven builds the browser application with two LMCode inputs. The published LMScript compiler produces bytecode from the handler source and schema, and the LMCode Java runtime loads that bytecode in the TeaVM application.

- [The compiler script](../scripts/compile-lmcode.mjs) imports the compiler API from the absolute path supplied through `LMCODE_COMPILER_MODULE`.
- [CI](../.github/workflows/ci.yml) installs the Java runtime from its own checkout root before building the application.
- [BrowserDom.java](../src/main/java/com/lmctl/demo/teavm/BrowserDom.java) registers typed Java host callbacks. [DemoHandlers.java](../src/main/java/com/lmctl/demo/teavm/DemoHandlers.java) loads the bytecode and schema and resolves handlers by annotation.
