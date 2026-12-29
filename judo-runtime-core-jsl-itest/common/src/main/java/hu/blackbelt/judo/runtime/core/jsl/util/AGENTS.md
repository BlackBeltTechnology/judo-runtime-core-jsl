# AGENTS.md — `judo-runtime-core-jsl-itest/common/src/main/java/hu/blackbelt/judo/runtime/core/jsl/util`

Testing utilities for intercepting and overriding system environment variables across integration tests.

| File | Purpose |
| --- | --- |
| `EnvironmentVariableMocker.java` | Replaces process environment so `System.getenv()` reads a pushed map. Delegates to `EnvironmentVariableMocker` of `system-stubs-core`. Exports `initMocked()`, `deinitMocked()`, `connect(Map)`, `pop()`, `remove(Map)`, all `synchronized`. Maps form a stack, null value hides variable. `deinitMocked()` drops all maps. Do not use `Mockito.mockStatic`: Mockito skips package-private methods of `java.*` classes. See JNG-6500. |
| `EnvironmentVariables.java` | Test resource managing temporary environment variable bindings during execution blocks. Extends `SingularTestResource` and implements `NameValuePairSetter`; exports `set(String, String)`, `and(String, String)`, `remove(String)`, `getVariables()`, activating changes via `doSetup()` and restoring environment via `doTeardown()`. |
