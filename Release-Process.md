# Release Process

These notes enumerate the steps required every time we release a new version of Arbor.

### Pre-release: update tags/versions and test

1. Create new temp-branch? v0.5.1-rc
2. Bump the `VERSION` file: https://github.com/arbor-sim/arbor/blob/master/VERSION
3. Update Python/pip/PyPi metadata and scripts
  - Update MANIFEST (required for PyPi step later): https://github.com/arbor-sim/arbor/blob/master/MANIFEST.in
  - also checkout `setup.cfg` and `setup.py`
4. Double check all examples/tutorials/etc not covered by CI
5. python setup.py sdist
6. python -m venv env
7. source env/bin/activate
8. move tarball here and extract
9. pip install --upgrade pip
10. pip install numpy
11. pip install ./arbor-0.5.1 --verbose
12. python -c 'import arbor; print(arbor.__config__)'
13. twine upload testpypi dist/* (have some testrepo)
14. create _another_ venv: python -m venv env && source env/bin/activate
15. pip install numpy
14. pip install -i https://test.pypi.org/simple/ arbor==0.5.1 --verbose
15. python -c 'import arbor; print(arbor.__config__)'

### Pre-release 2

1. Create/overwrite ciwheel-branch with the above branch, and push to Github.
2. Collect artifact from GA run.
3. twine upload testpypi dist/*
4. Ask users to test the above.
5. twine upload pypi dist/*
6. create _another_ venv: python -m venv env && source env/bin/activate
7. pip install numpy
8. pip install -i https://test.pypi.org/simple/ arbor==0.5.1 --verbose
9. python -c 'import arbor; print(arbor.__config__)'

### Release

4. Tag and release: https://github.com/arbor-sim/arbor/releases
5. [AUTOMATED](https://github.com/arbor-sim/arbor/blob/master/.github/workflows/ebrains.yml) push to git@gitlab.ebrains.eu:arbor-sim/arbor.git

### Post release

6. Upload new version to PyPi
  - twine upload dist/*
  - Use GH action?
7. Update spack package [make PR here](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/arbor/package.py)
8. Add release for citation on Zenodo
9. Add tagged version of docs on ReadTheDocs
10. HBP internal admin
  - [Plus](https://plus.humanbrainproject.eu/components/2691/)
  - [TC Wiki](https://wiki.ebrains.eu/bin/view/Collabs/technical-coordination/EBRAINS%20components/Arbor/)
  - [KG](https://kg.ebrains.eu/search/instances/Software/80d205a9-ffb9-4afe-90b8-2f12819950ec) - [Update howto](https://github.com/bweyers/HBPVisCatalogue/wiki/How-to-start-software-meta-data-curation%3F#update-curated-software).
  - Send an update to the folk in charge of HBP Twitter if we want to shout about it

# Python configuration

Here is a description of the steps required to release a version of
Arbor to PyPi so that it can be installed using pip.
In the example below, we are working with v0.4.

**Quick steps to test installation**

```
python -m venv env
source env/bin/activate
pip install --upgrade pip

# test out basic install
pip install git+https://github.com/arbor-sim/arbor.git@v0.4-rc --verbose

# test out a fancy install (depends on what you have available)
pip install --install-option='--vec' --install-option='--gpu=cuda' --install-option='--mpi' git+https://github.com/arbor-sim/arbor.git@v0.4-rc --verbose

# test out installation
python -c 'import arbor; print(arbor.__config__)'

# I get the following output:
#   {'mpi': False, 'mpi4py': False, 'gpu': True, 'vectorize': True, 'version': '0.4', 'source': '2020-10-07 21:06:47 +0200 4a94032abe2925e462727400105c6c55ef4d87c5', 'arch': 'native'}
```

### set up a clean environment

```bash
python3 -m venv env
source env/bin/activate
pip install --upgrade pip
pip install wheel
pip install twine
```

### create a new branch

```bash
git checkout -b v0.4-rc
```

### update VERSION

```bash
vim VERSION
```

### test

```
git push origin v0.4-rc

# try to install in your virtual env

pip install git+https://github.com/arbor-sim/arbor.git@v0.4-rc

# try out some different options

pip install --install-option='--vec' --install-option='--gpu=cuda' git+https://github.com/arbor-sim/arbor.git@v0.4-rc
```

### create source distribution

```bash
python setup.py sdist
# check the distribution:
ls dist
# prints the following for this use case:
#     arbor-0.4.tar.gz
```

The source distribution can be expanded somewhere and you can try to install from there.
This can save you the latency of uploading it to TestPyPi to discover that there was an issue.

```bash
cp dist/arbor-0.4.tar.gz ~/tmp
cd ~/tmp
tar -xzvf arbor-0.4.tar.gz
cd arbor-0.4
# you can check the auto-generated PKF-INFO file.
# check for 'UNKNOWN' in PKG-INFO, which usually indicates incorrect/missing information
# in the setup.py file.
python setup.py install
```

# upload it to testpypi

```
python3 -m twine upload --repository testpypi dist/*
```

**note** give the package a different name in the `config.py` if you have to upload multiple times.

