### Build and Run ALL Unit Test Cases

By default, all the test cases are run under [Valgrind](https://github.com/cmu-db/peloton/wiki/Valgrind). To run all the unit test cases :

```Shell
make check
```

**NOTE:** If your machine has more than `8 GB` DRAM and `4 physical cores`, you can increase the _concurrency settings_ of make.

```Shell
make check -j4
```

### Run SPECIFIC Unit Test Case (After building)

To run only a particular test under `Valgrind` (once it has already been built) :

```Shell
valgrind "--trace-children=yes" "--leak-check=full" "--track-origins=yes" \
"--soname-synonyms=somalloc=*jemalloc*" \
"--error-exitcode=1" \
"--suppressions=/$LOCATION_OF_PELOTON_SOURCE_DIR/third_party/valgrind/valgrind.supp" \
/$LOCATION_OF_PELOTON_BUILD_DIR/tests/sample_test
```