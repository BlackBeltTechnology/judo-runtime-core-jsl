# AGENTS.md — `judo-runtime-core-jsl-spring-itest/src/main/java/hu/blackbelt/judo/runtime/core/jsl/spring`

Spring Boot application entry point for JSL runtime Spring integration test executions.

| File | Purpose |
| --- | --- |
| `JudoRuntimeCoreSpringApplication.java` | Spring Boot entry point of the JSL core runtime integration tests. Annotated with `@SpringBootApplication`; `main(String[])` runs the application, `ready()` logs startup completion on `ApplicationReadyEvent`. |
