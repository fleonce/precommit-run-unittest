# Pre-commit hook to launch unittests via a separate script

To better isolate tests from the rest of the python codebase,
they can be moved to a separate directory, `tests` in this instance.

This pre-commit hook allows launching these tests via a wrapper/management script
that is assumed to be named `run_tests.py` and located inside the `tests` folder.

In particular, this hook runs the following command when the hook is called:
```shell
python3 tests/run_tests.py
```
