# Tests

Find where the tests would stay green while the behavior is broken. Load the `writing-tests` skill and find the rules the project has written down for tests, then look for:

- behavior the change adds or alters that no test would catch breaking;
- tests that can't fail for the reason they claim to test, such as one that checks a mock or repeats the code it tests;
- tests the change removed, skipped or loosened while the behavior they covered remains;
- a broken written rule.

Run the tests the change touches. When reading alone doesn't show whether a test would catch a break, make that break in a temporary copy and run the test.

**Proof:** a specific break in the code and the tests that still pass with it, or the rule, quoted. For a test that fails on the code as it stands, its output.

Done when you have matched every behavior the change adds or alters with the test that would catch it breaking, and checked every changed test against the written rules.
