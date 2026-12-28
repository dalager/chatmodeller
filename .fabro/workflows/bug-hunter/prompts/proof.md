How to prove it
1. Make your copy with `/tmp/hunt/bin/copy-code DIR`, then read the code the claim is about and the code that calls it.
2. Write the smallest test that calls the code through its public interface with the claimed input. Save it as exactly `DIR/src/hunt.test.tsx`. Put everything the test needs, such as setup for `jsdom` and fake data, in that one file: it is copied alone to a clean copy of the repository and run there, so a helper file next to it will be missing. Import the real code; never paste a copy of it into the test, and never change the copied source to make the test fail.
3. The test must print a line starting with `BUG REPRODUCED` and exit with code 1 when the bug is there, and print `OK` and exit with code 0 when it is not. If the code might never finish, put your own time limit of at most 20 seconds in the test, using a worker or child process when the loop is synchronous. A test that fails for another reason, such as a bad import, proves nothing.
4. If the bug is real, make a second copy with `/tmp/hunt/bin/copy-code DIR/fixed`, apply the smallest fix there, copy the test in, and check that it now passes. Leave `DIR/src` unfixed: a script runs your test again on the original code.

Verdicts
- `demonstrated`: the test printed `BUG REPRODUCED` on the original code.
- `confirmed_by_reading`: the bug is certain from the code, but a test is not practical here.
- `rejected`: the code does what it promises, the input cannot occur, or this is only a matter of taste. Say that an input cannot occur only when you have checked every way in, including saved data and what other services return. Being rare is no reason to reject: someone else decides how much a bug matters.

Severity
- `high`: ordinary input gives a wrong result with no error, loses data, or never finishes.
- `medium`: it crashes on ordinary input, or gives a wrong result only on unusual input.
- `low`: the rest. Between two labels, choose the lower.
