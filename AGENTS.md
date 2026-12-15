# Contributor and agent rules

## Tests

Every test must be able to fail on a real bug. Do not add tests that:

- assert that a mock or stub returns what it was set up to return;
- restate a constant or copy the implementation's own logic;
- check what the Swift type checker already enforces;
- only check that code runs, without asserting any behavior.

Simple tests are fine when they cover real behavior. A good check: break the
code under test on purpose (a mutation) and confirm the test fails.

Run the tests with `swift test` on macOS.
