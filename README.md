# NJUEmulator-test-expression

Random expression generator and validation tests for NJU ICS Lab1.

## Build and test

Requires GCC, Make and Python 3. Run commands from the repository root:

```bash
# Build the expression generator.
make

# Generate ten expressions with their expected results.
./gen-expr 10

# Run diversity analysis without the external reference evaluator.
python3 test.py --only diversity -n 100

# Download the course reference evaluator if needed and run all checks.
python3 test.py -n 1000
```

`test.py` builds the generator when needed. Compilation and tests are independent
of Git staging and commits; save source changes with explicit Git commands.
The full correctness check requires access to the course reference download.
