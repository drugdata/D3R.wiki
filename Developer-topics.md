[flake]: https://flake8.readthedocs.org/en/2.4.1

This page contains developer information about [CELPP](CELPP)

[Cutting D3R Release aka Deploying D3R](Deploying-D3R)

[CELPP Technical documentation](CELPP)

[Current cronjobs on celpp1](Current-cronjobs-on-celpp1)

[Commandline scripts in D3R](D3R-scripts)

[CELPP on TSCC Cluster](CELPP-on-TSCC-Cluster)

[Creating D3R Singularity image to run D3R on compute clusters](Creating-D3R-Singularity-image-to-run-D3R-on-compute-clusters)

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

**Example**
```Bash
$ make test
python setup.py test
running test
running egg_info
writing requirements to d3r.egg-info/requires.txt
writing d3r.egg-info/PKG-INFO
writing top-level names to d3r.egg-info/top_level.txt
writing dependency_links to d3r.egg-info/dependency_links.txt
reading manifest file 'd3r.egg-info/SOURCES.txt'
reading manifest template 'MANIFEST.in'
warning: no previously-included files matching '__pycache__' found under directory '*'
writing manifest file 'd3r.egg-info/SOURCES.txt'
running build_ext
test_BlastNFilterTask (tests.test_task.TestD3rTask) ... ok
test_BlastNFilterTask_can_run (tests.test_task.TestD3rTask) ... No handlers could be found for logger "d3r.task"
ok
test_BlastNFilterTask_run_with_can_run_already_set_false (tests.test_task.TestD3rTask) ... ok
test_BlastNFilterTask_run_with_error (tests.test_task.TestD3rTask) ... ok
test_BlastNFilterTask_run_with_exception (tests.test_task.TestD3rTask) ... ok
test_BlastNFilterTask_run_with_success (tests.test_task.TestD3rTask) ... ok
test_BlastNFilterTask_update_status_from_filesystem (tests.test_task.TestD3rTask) ... ok
test_D3RTask (tests.test_task.TestD3rTask) ... ok
test_D3RTask_build_from_address (tests.test_task.TestD3rTask) ... ok
test_D3RTask_can_run (tests.test_task.TestD3rTask) ... ok
test_D3RTask_create_dir (tests.test_task.TestD3rTask) ... ok
test_D3RTask_end (tests.test_task.TestD3rTask) ... ok
test_D3RTask_get_dir (tests.test_task.TestD3rTask) ... ok
test_D3RTask_get_smtp_server (tests.test_task.TestD3rTask) ... ok
test_D3RTask_run (tests.test_task.TestD3rTask) ... ok
test_D3RTask_start (tests.test_task.TestD3rTask) ... ok
test_D3RTask_update_status_from_filesystem (tests.test_task.TestD3rTask) ... ok
test_D3RTask_write_to_file (tests.test_task.TestD3rTask) ... ok
test_DataImportTask_get_nonpolymer_tsv (tests.test_task.TestD3rTask) ... ok
test_DataImportTask_get_sequence_tsv (tests.test_task.TestD3rTask) ... ok
test_DataImportTask_update_status_from_filesystem (tests.test_task.TestD3rTask) ... ok
test_MakeBlastDBTask (tests.test_task.TestD3rTask) ... ok
test_get_dir_name (tests.test_task.TestD3rTask) ... ok
test_find_latest_weekly_dataset (tests.test_util.TestUtil) ... ok
test_find_latest_year (tests.test_util.TestUtil) ... ok
test_get_lock (tests.test_celpprunner.TestCelppRunner) ... ok
test_parse_arguments (tests.test_celpprunner.TestCelppRunner) ... ok
test_run_stage_blast (tests.test_celpprunner.TestCelppRunner) ... ok
test_run_stage_blast_data_import_missing (tests.test_celpprunner.TestCelppRunner) ... ok
test_run_stage_blast_has_error (tests.test_celpprunner.TestCelppRunner) ... ok
test_run_stage_dock (tests.test_celpprunner.TestCelppRunner) ... ok
test_run_stage_no_weekly_datasetfound (tests.test_celpprunner.TestCelppRunner) ... ok
test_run_stage_evaluation (tests.test_celpprunner.TestCelppRunner) ... ok
test_setup_logging (tests.test_celpprunner.TestCelppRunner) ... ok

----------------------------------------------------------------------
Ran 34 tests in 0.055s

OK

```

To run unit tests on multiple versions of python.  This requires **tox** be installed
```Bash
make test-all
```
To test just a single module (ie test_celpprunner.py just pass the module name minus .py with tests. )

```Bash
# to tests tests/test_celpprunner.py
python setup.py test -s tests.test_celpprunner

# or to run tests/celpp/test_task.py
python setup.py test -s tests.celpp.test_task
```

# Coding conventions

There is a **make** target named **lint**  setup to verify the code adheres to standard python conventions.  This target requires [flake8][flake] python package to be installed.

To check code is compliant run the following:

```Bash
make lint
```

The above command will output all the problems found.

**Example:**
```Bash
make lint
flake8 d3r tests
d3r/blastnfilter.py:9:1: E302 expected 2 blank lines, found 1
d3r/blast/parse_alignment.py:3:1: F401 'Hit' imported but unused
d3r/blast/parse_alignment.py:5:1: E302 expected 2 blank lines, found 1
d3r/blast/parse_alignment.py:7:80: E501 line too long (111 > 79 characters)
d3r/blast/parse_alignment.py:8:80: E501 line too long (114 > 79 characters)
d3r/blast/parse_alignment.py:9:80: E501 line too long (100 > 79 characters)
```

# Deploying D3R

To make a wheel file that can be installed on another machine with **pip install** run:

```Bash
make dist
```

The wheel file will be created under **dist/** directory

[Cutting D3R Release](Deploying-D3R)

