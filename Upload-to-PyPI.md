## Install Twine using pip
```
$ pip install twine
```
## Upload to PyPI
```
$ cd /path/to/pyslurm
$ python setup.py sdist
$ twine upload dist/*
$ rm -rf build/ dist/
```
