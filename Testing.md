## Running the Tests

To run the tests for multiple Python versions, compile the docs, and check style, use [tox](http://tox.readthedocs.org). Just type `tox` or use something like `tox -e py27` to test a specific configuration. [detox](https://pypi.python.org/pypi/detox/) makes this go faster.

You can disable a hand-selected set of "slow" tests by setting the environment variable SKIP_SLOW_TESTS before running them.

Other ways to run the tests:

* `python testall.py` (ditto)
* `python -m unittest discover -p 'test_*'` (ditto)
* [pytest](http://pytest.org)

You can also see the latest test results on [Linux](https://github.com/beetbox/beets/actions) and on [Windows](https://ci.appveyor.com/project/beetbox/beets/).

### Test Dependencies

The tests have a few more dependencies than beets itself. (The additional dependencies consist of testing utilities and dependencies of non-default plugins exercised by the test suite.) The dependencies are listed as under 'test' in `extras_require` in setup.py](https://github.com/beetbox/beets/blob/master/setup.py#L99). To install the test dependencies, run `python -m pip install .[test]`. Or, just run a test suite with `tox` which will install them automatically.

### Writing Tests

Writing tests is done by adding or modifying files in folder [test](https://github.com/beetbox/beets/tree/master/test). Take a look at https://github.com/beetbox/beets/blob/master/test/test_template.py#L224 to get a basic view on how tests are written. Despite using `pytest` as a test runner, we prefer to write tests using the standard [unittest](https://docs.python.org/3.8/library/unittest.html) testing framework.

Any tests that involve sending out network traffic e.g. an external API call, should be skipped normally and run under our weekly [integration test](https://github.com/beetbox/beets/actions?query=workflow%3A%22integration+tests%22) suite. These tests can be useful in detecting external changes that would affect `beets`. In order to do this, simply add the following snippet before the applicable test case:
```
    @unittest.skipUnless(
        os.environ.get('INTEGRATION_TEST', '0') == '1',
        'integration testing not enabled')
```
If you do this, it is also advised to create a similar test that 'mocks' the network call and can be run under normal circumstances by our CI and others.
See [unittest.mock](https://docs.python.org/3/library/unittest.mock.html) for more info. 

#### Basics
* Your file should contain a class derived from unittest.TestCase
* Each method in this class which name starts with the letters _test_ will be executed to test functionality
* Errors are raised with these methods:
  * `self.assertEqual`
  * `self.assertTrue`
  * `self.assertFalse`
  * `self.assertRaises`
* For detailed information see [Python unittest](https://docs.python.org/2/library/unittest.html)
* **AVOID** using the `start()` and `stop()` methods of `mock.patch`, as they require manual cleanup. Use the annotation or context manager forms instead.

#### Running single tests
While you are writing you may want to test your new test. Assuming the test file you are working on is _test_template.py_, you can run this test by typing `nosetests test.test_template` in a shell in the root directory of your beets repository


## Red Flags

`tox -e cov` will add coverage info for tests: Coverage is pretty low still -- see the current status on [Codecov](https://codecov.io/github/beetbox/beets).

The [pytest-random](https://github.com/klrmn/pytest-random) plugin makes it easy to randomize the order of tests. `py.test test --random` will occasionally turn up failing tests that reveal ordering dependencies—which are bad news!