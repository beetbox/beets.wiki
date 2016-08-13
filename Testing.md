## Running the Tests

The usual way to run the tests is with [nose](https://nose.readthedocs.org/en/latest/). Just type `nosetests` in the beets repository.

To run the tests for multiple Python versions, compile the docs, and check style, use [tox](http://tox.readthedocs.org). Just type `tox` or use something like `tox -e py27` to test a specific configuration. [detox](https://pypi.python.org/pypi/detox/) makes this go faster.

You can disable a hand-selected set of "slow" tests by setting the environment variable SKIP_SLOW_TESTS before running them.

Other ways to run the tests:

* `python setup.py test` (although log messages are not silenced)
* `cd test ; python testall.py` (ditto)
* [py.test](http://pytest.org)

You can also see the latest test results on [Linux](https://travis-ci.org/beetbox/beets/) and on [Windows](https://ci.appveyor.com/project/beetbox/beets/).

### Test Dependencies

The tests have a few more dependencies than beets itself. (The additional dependencies consist of testing utilities and dependencies of non-default plugins exercised by the test suite.) The dependencies are listed as [`tests_require` in setup.py](https://github.com/beetbox/beets/blob/master/setup.py#L99).

### Writing Tests

Writing tests is done by adding or modifying files in folder [test](https://github.com/beetbox/beets/tree/master/test). Take a look at https://github.com/beetbox/beets/blob/master/test/test_template.py#L224 to get a basic view on how tests are written.

#### Basics
* Your file should contain a class derived from unittest.TestCase
* Each method in this class which name starts with the letters _test_ will be executed to test functionality
* Errors are raised with these methods:
  * `self.assertEqual`
  * `self.assertTrue`
  * `self.assertFalse`
  * `self.assertRaises`
* For detaild information see [Python unittest](https://docs.python.org/2/library/unittest.html)
* **AVOID** using the `start()` and `stop()` methods of `mock.patch`, as they require manual cleanup. Use the annotation or context manager forms instead.

#### Running single tests
While you are writing you may want to test your new test. Assuming the test file you are working on is _test_template.py_, you can run this test by typing `nosetests test.test_template` in a shell in the root directory of your beets repository


## Red Flags

`nosetests --with-coverage`: Coverage is pretty low still -- see the current status on [Codecov](https://codecov.io/github/beetbox/beets).

`python -3 testall.py`: Raises a few warnings, and a _lot_ of warnings for
Mutagen. Right now, the warnings are: buffer has been replaced with memoryview
in py3k, and we use some integer division.

Use [unicode-nazi](http://pypi.python.org/pypi/unicode-nazi). This tool finds lots of places
where we're sloppy about Unicode strings. Try running `python -m unicodenazi beet version`
or putting `import unicodenazi` at the top of `testall.py`.

The [pytest-random](https://github.com/klrmn/pytest-random) plugin makes it easy to randomize the order of tests. `py.test test --random` will occasionally turn up failing tests that reveal ordering dependencies—which are bad news!