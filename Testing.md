### Build and Run ALL Unit Test Cases

By default, all the test cases are run under [Valgrind](https://github.com/cmu-db/peloton/wiki/Valgrind). To run all the unit test cases :

```
make check -j2
```

If your machine has more than `8 GB` DRAM and `4 physical cores`, you can increase the concurrency settings of make.

```
make check -j4
```

### Run SPECIFIC Unit Test Case

To run only a particular test under `Valgrind` (once it has already been built) :

```
valgrind --leak-check=yes --trace-children=yes --track-origins=yes ./build/tests/sample_test
```