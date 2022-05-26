# Introduction

This is `odc-stac` wiki. It will mostly contain examples, recipes and announcements.

# Announcements

## May 26 2022
Version `0.3.0rc1` is available

- PyPi: [odc-stac==0.3.0rc1](https://pypi.org/project/odc-stac/0.3.0rc1/), [Conda](https://anaconda.org/cf-staging/odc-stac)
    - `pip install "odc-stac==0.3.0rc1"`
    - `mamba install "odc-stac==0.3.0rc1"`
- This is probably last pre-release before `0.3.0`
- Much smaller set of dependencies (no `datacube` and all it's libraries), uses [odc-geo](https://odc-geo.readthedocs.io/) for geometry types
- Supports data loading into arbitrary [GeoBox](https://odc-geo.readthedocs.io/en/latest/intro-geobox.html) (generate rotated images)
  - See [[Generating Rotated Images to Save Space]]
- Supports local multi-threading without Dask (can fill your memory with data almost to 100%)
- Can use `tqdm` for progress reporting when loading without Dask

# Examples

This section is for links to code samples either within this wiki or external.

- [[Generating Rotated Images to Save Space]]

# Recipes

This section is for links to deployment related content.

# Proposals

This section is for links to wiki pages proposing new features and improvements.

