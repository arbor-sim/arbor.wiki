# Release Process

These notes enumerate the steps required every time we release a new version of Arbor.

### Before release

1. Bump the `VERSION` file: https://github.com/arbor-sim/arbor/blob/master/VERSION
2. Update Python/pip/PyPi metadata and scripts
  - Update MANIFEST (required for PyPi step later): https://github.com/arbor-sim/arbor/blob/master/MANIFEST.in
  - also checkout `setup.cfg` and `setup.py`
3. Double check all examples/tutorials/etc not covered by CI

### Release

4. Tag and release: https://github.com/arbor-sim/arbor/releases

### Post release

5. Upload new version to PyPi
  - TODO put the steps here, as soon as I figure them out again
6. Update spack package
7. Add release for citation on Zenodo
8. Add tagged version of docs on ReadTheDocs
9. HBP internal admin
  - [Plus](https://plus.humanbrainproject.eu/components/2691/)
  - [TC Wiki](https://wiki.ebrains.eu/bin/view/Collabs/technical-coordination/EBRAINS%20components/Arbor/)
  - [KG](https://kg.ebrains.eu/search/instances/Software/80d205a9-ffb9-4afe-90b8-2f12819950ec) - (reportedly unimportant, listed for completeness sake)
  - Send an update to the folk in charge of HBP Twitter if we want to shout about it

