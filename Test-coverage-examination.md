# Test coverage examination

## Preparation

- Install `lcov` package.
- If necessary, add something like this to `~/.lcovrc`:

        geninfo_gcov_tool = gcov-8

    This needs to match the compiler you are using.

## Execution

```sh
./configure CFLAGS=--coverage ...
make
lcov -q --no-external -c -i -d . -o lcov_base.info
make check
lcov -q --no-external -c -d . -o lcov_test.info
genhtml -q --legend -o coverage lcov_base.info lcov_test.info
$BROWSER coverage/index.html
# before running make check again:
rm **/*.gcda
```

It would be useful to add `--exclude` flags to ignore some stuff from libusual and other things, but I haven't figured out the right incantation for that yet.