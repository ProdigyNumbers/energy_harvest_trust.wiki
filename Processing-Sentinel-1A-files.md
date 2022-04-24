- Naming convention of tif and csv files that are downloaded from Google Earth Engine is described [here] (https://sentinels.copernicus.eu/web/sentinel/user-guides/sentinel-1-sar/naming-conventions)

- E.g. and file name : `'S1A_IW_GRDH_1SDV_20200129T005144_20200129T005209_031008_038FC7_7B38'` stands for:
  - S1A : Mission identifier, S1A = Sentinel-1A
  - IW : The Mode/ Beam identifies the S1-S6 beams for SM products and IW, EW and WV for products from the respective modes.
  - GRDH : where GRD stands for product type and H stands for High Resolution class
  - 1SDV : 1 = Processing Level, S = Standard Product Class, DV = Polarization, Dual VV + VH 
  - 20200129T005144 : Start Date / Time
  - 20200129T005209 : Stop Date / Time
  - 031008 : Absolute Orbit Number
  - 038FC7 : The mission data-take identifier
  - 7B38 : Image Number

- For a specific polygon there will be 31 images for the whole year.
- Since there are 189 Fields, we expect a total of 189 * 31 = 5859 images
- For 316 Non-Fields we expect a total of 316 * 31 = 9796 images

- After experimenting with the current batch download script we see that since the fields are very close to each other, the image name: `S1A_IW_GRDH_1SDV_20200105T005145_20200105T005210_030658_03837F_FB13` for 
  - field:
```json
{
      "type": "Polygon",
      "coordinates": [
        [
          [76.57427788651337, 30.538007281453204],
          [76.57415986931672, 30.537268025533844],
          [76.57455683625092, 30.536852191606464],
          [76.57479287064423, 30.537914874771012]
        ]
      ],
      "evenOdd": true
    },
```

is the same as the image name for field:

```geojson
{
      "type": "Polygon",
      "coordinates": [
        [
          [76.58112158998458, 30.538315602850563],
          [76.5815400145909, 30.53792287509078],
          [76.58165803178755, 30.537913634418477],
          [76.58166876062361, 30.538375666956156],
          [76.58175995573012, 30.539073331922694],
          [76.58059587701766, 30.53920731998495],
          [76.58053686841933, 30.53892086252352],
          [76.5803866647145, 30.538006041101863],
          [76.58068707212416, 30.537945976767656]
        ]
      ],
      "geodesic": true,
      "evenOdd": true
    },
```
To overcome this issue we enumerate through the geojson of polygons and create a subdirectory with name `Polygon_<index>` so that the images for each field are downloaded separately. After batch processing script has ran successfully observe the a list of directories are created in `data/output/only_fields/Polygon_0`, ...., `data/output/only_fields/Polygon_188` and each directory will have 31 images since we consider one whole year interval.