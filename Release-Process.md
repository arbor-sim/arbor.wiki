# Release Process

These notes enumerate the steps required every time we release a new version of Arbor.

### Pre-release: update tags/versions and test

See https://docs.arbor-sim.org/en/latest/contrib/release.html

### Pre-release: manually test

See https://docs.arbor-sim.org/en/latest/contrib/release.html

### Pre-release: ciwheel/automated test

See https://docs.arbor-sim.org/en/latest/contrib/release.html

### Release

See https://docs.arbor-sim.org/en/latest/contrib/release.html

### Post release

1. See https://docs.arbor-sim.org/en/latest/contrib/release.html
2. In the same PR with the update to `spack/package.py`, might as well bump `VERSION` file.
3. Announce on our website
4. Add release for citation on Zenodo, add new ID to docs
5. Add tagged version of docs on ReadTheDocs (should happen automatically)
6. HBP internal admin
  - [Plus](https://plus.humanbrainproject.eu/components/2691/)
  - [TC Wiki](https://wiki.ebrains.eu/bin/view/Collabs/technical-coordination/EBRAINS%20components/Arbor/)
  - [KG](https://kg.ebrains.eu/search/instances/Software/80d205a9-ffb9-4afe-90b8-2f12819950ec) - [Update howto](https://github.com/bweyers/HBPVisCatalogue/wiki/How-to-start-software-meta-data-curation%3F#update-curated-software).
    - Supported file formats (ie [ContentTypes](https://humanbrainproject.github.io/openMINDS/v3/core/v4/data/contentType.html)), [details](https://github.com/HumanBrainProject/openMINDS_core/tree/v3/instances/data/contentTypes)
  - Send an update to the folk in charge of HBP Twitter if we want to shout about it
7. FZJ admin
  - https://juser.fz-juelich.de/submit
