# Edge Security Policy Engine

A fail-closed API gateway request policy evaluator implemented in Java. Evaluates incoming requests in deterministic defense-in-depth order: per-IP token-bucket rate limiting, token authentication, Broken Object Level Authorization (BOLA) ownership checks, and positive-allowlist schema validation.

## System Boundary & Attribution
- **Implemented (`EdgePolicy.java`):** Per-IP lazy token-bucket rate limiter (`allowRateLimit`), segment-level authentication and fail-closed BOLA ownership verifier (`checkAuthAndBola`), positive-allowlist payload schema validator (`validateSchema`), and ordered evaluation pipeline (`evaluate`).
- **Provided Coursework Scaffold:** Request simulation driver (`Main.java`), `Makefile`, and replay trace suites (`test_tr/`) provided as part of CSC 138 (Computer Networks) at CSU Sacramento.

## Build & Run
```bash
javac -Xlint:all Main.java EdgePolicy.java
java Main test_tr/mixed.trace
```
