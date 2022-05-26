Image below shows NIR band of Lansat8 captured on 2021-07-01 displayed in QGIS.

![screenshot-qgis-ls8-nir-rotated-30m](https://user-images.githubusercontent.com/1428024/170399390-abee9d46-4a87-44cb-9d23-c62c7717b575.png)

This image was loaded using STAC metadata with `odc-stac==0.3.0rc1`. Exact query shown below:

```python
catalog = pystac_client.Client.open("https://planetarycomputer.microsoft.com/api/stac/v1")
items = catalog.search(
    collections=["landsat-8-c2-l2"],
    datetime="2021-07-01T08:00:00Z/2021-07-01T09:00:00Z",
    bbox=(-180, -50, 180, 50))
```

Compute Polygon of the pass in `EPSG:3857`:

```python
ls8_pass = geom.unary_union(
    geom.Geometry(item.geometry, "epsg:4326").to_crs("epsg:3857") for item in items
)
```

Constructing rotated [GeoBox](https://odc-geo.readthedocs.io/en/latest/intro-geobox.html) that fits the data:
- rotate geometry by appropriate amount for the data (about 13 degrees)
- construct axis aligned geobox in rotated space with desired resolution
- rotate geobox the other way

```python
gbox = Affine.rotation(-a) * GeoBox.from_geopolygon(
    ls8_pass.transform(Affine.rotation(a)),
    resolution=res,
)
```

Full code of the script is in [docs/samples/save-cog-from-stac.py](https://github.com/opendatacube/odc-stac/blob/c0cb7096de38632c333caabe59da7a9e0cf33c9e/docs/samples/save-cog-from-stac.py). You can run it on [Planetary Computer](https://planetarycomputer.microsoft.com/) or *"at home"*, although I'd recommend reducing resolution if running outside of Azure cloud.

```bash
pip install odc-stac==0.3.0rc1
wget https://raw.githubusercontent.com/opendatacube/odc-stac/c0cb7096de38632c333caabe59da7a9e0cf33c9e/docs/samples/save-cog-from-stac.py
python save-cog-from-stac.py
```











