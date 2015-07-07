# Building D3R

D3R uses a **Makefile** to handle the tasks of building D3R.

Running **make** with no options will show all the targets that can be invoked:

```Bash
$ make
clean - remove all build, test, coverage and Python artifacts
clean-build - remove build artifacts
clean-pyc - remove Python file artifacts
clean-test - remove test and coverage artifacts
lint - check style with flake8
test - run tests quickly with the default Python
test-all - run tests on every Python version with tox
coverage - check code coverage quickly with the default Python
docs - generate Sphinx HTML documentation, including API docs
release - package and upload a release
dist - package
install - install the package to the active Python's site-packages
```

# Testing D3R

To run unit tests on currently installed version of python
```Bash
make test
```

To run unit tests on multiple versions of python.  This requires **tox** be installed
```Bash
make test-all
```

# Deploying D3R

To make a wheel file that can be installed on another machine with **pip install** run:

```Bash
make dist
```

The wheel file will be created under **dist/** directory

For deployment to **nif1** see [Deploying D3R to nif1](Deploying-D3R-to-nif1)