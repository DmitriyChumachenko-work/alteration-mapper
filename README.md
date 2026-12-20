# alteration-mapper

> **Archived.** This code now lives in [mineral-screening/quicklook](https://github.com/DmitriyChumachenko-work/mineral-screening/tree/main/quicklook), next to the DEM-based screening it complements. This repository is kept read-only for reference.

**Screen a region for hydrothermal alteration, the surface footprint of many gold and copper
deposits, from free Sentinel-2 imagery.** The tool computes clay and iron-oxide band ratios,
removes vegetation, water, clouds and snow, combines the ratios into one prospectivity score and
exports the strongest anomalies as ranked target polygons.

![Cuprite, Nevada](docs/cuprite_map.png)

*Sentinel-2 L2A, tile 11SMB, 15 August 2024 (0.1 % cloud), 20 m, about 19 × 18 km around
Cuprite, Nevada, the classic test site for mineral mapping from space. Contains modified
Copernicus Sentinel data 2024.*

## Result on the test site

Cuprite has two well-documented alteration centres, East and West Cuprite, on either side of
US Highway 95, mapped in detail by the USGS with airborne hyperspectral data. With default
settings the tool returns 52 targets of at least 1 ha; **all five top-ranked targets fall in the
East Cuprite centre** (around 117.17–117.19° W, 37.53–37.57° N), and the West Cuprite centre
stands out in the clay ratio and the score map. Bright playa sediments in the east also show a
moderate clay signal, a known false positive of SWIR ratios that field checks or ASTER /
hyperspectral data resolve.

## Method

| Step | Detail |
|---|---|
| Data | Sentinel-2 L2A surface reflectance, bands B02 B03 B04 B8A B11 B12 + SCL, resampled to 20 m |
| Clay / hydroxyl | B11 / B12 (Al-OH and Mg-OH absorption near 2.2 µm) |
| Ferric iron | B04 / B02 (hematite, goethite) |
| Ferrous iron | B12 / B8A + B03 / B04 |
| Mask | NDVI > 0.3 (vegetation), MNDWI > 0.1 (water), SCL cloud, shadow, snow |
| Score | weighted sum of positive robust z-scores (median / MAD): clay 0.40, ferric 0.35, ferrous 0.25 |
| Targets | pixels above the 98th percentile, polygonised, ≥ 1 ha, ranked by mean score, WGS 84 GeoJSON |

Ratios follow van der Meer et al. (2014), *Potential of ESA's Sentinel-2 for geological
applications*, Remote Sensing of Environment.

## Install and run

```bash
pip install -e .            # Python 3.9+
pip install -e .[test] && pytest

# download the bands of one scene from the free Sentinel-2 COG bucket on AWS
S=https://sentinel-cogs.s3.us-west-2.amazonaws.com/sentinel-s2-l2a-cogs/11/S/MB/2024/8/S2A_11SMB_20240815_0_L2A
mkdir cuprite && for b in B02 B03 B04 B8A B11 B12 SCL; do curl -o cuprite/$b.tif $S/$b.tif; done

alteration-map cuprite --bbox -117.32 37.46 -117.10 37.62 -o out --title "Cuprite, Nevada"
# -> out/score.tif, out/targets.geojson, out/map.png   (about 2 s)
```

Pick a dry-season, cloud-free scene: snow, moisture and green vegetation hide the mineral signal.

## Limits

This is a first-pass screening tool. Sentinel-2 has only two SWIR bands, so it separates "clay
or carbonate" from "no clay" but not kaolinite from alunite or muscovite; ASTER SWIR or
hyperspectral data do that. Targets need structural context (faults from a DEM), geology maps
and field checks before any decision.

## License

MIT
