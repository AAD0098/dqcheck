# Contributing to dqcheck

## Reproduce the behavior

From the repository root, use a fresh virtual environment.

```bash
python -m pip install -e ".[dev,excel]"
python -m pytest -q
```

[Open an issue](https://github.com/namrathalearning0210/dqcheck/issues/new) with the smallest synthetic input you can make, the full command, your Python and pandas versions, and the expected and actual findings and exit codes. Replace personal details and internal identifiers before posting.

## Submit a change

1. Create a branch for one change. For a bug, add a test that reproduces it before editing the implementation.
2. Keep the check logic in `src/dqcheck/core.py` and command-line behavior in `src/dqcheck/cli.py`.
3. Include a valid input as a negative control. If a severity changes, check both the default and strict exit codes.
4. Run the suite. Update the example report if the output changed intentionally.
5. Explain the user impact, test results and any compatibility concerns in your pull request.

## Release checks for maintainers

- Check CI on the exact commit intended for release.
- Install from a clean checkout. Run both sample files and verify exit codes 1 and 0 respectively.
- Confirm that the package version, release tag and release notes agree. Include any changes to exit codes.
- Verify a clean installation from the published tag before announcing it.
