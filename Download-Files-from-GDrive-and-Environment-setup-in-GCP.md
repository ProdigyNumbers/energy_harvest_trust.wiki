## Download files from GDrive

1. The script [gdrive_download.py](https://github.com/ProdigyNumbers/energy_harvest_trust/blob/main/apps/gdrive_download.py) is to be used to download all data from the internal GDrive. This script is not yet functional as it needs a `credentials.json` to be created and used. (I still have not been able to figure out how to do this.)

As a stop gap the data has been downloaded directly to the GCP machine and can be found in the following directory structure:
```
energy_harvest_trust
│   ...
│
└───data
│   │   ...
│   │
│   └───gdrive
│       │   2_Apr_2022/
│       │   18_Apr_2022/
│       │   ...
```

2. The following script: [txt2geojson.py](https://github.com/ProdigyNumbers/energy_harvest_trust/blob/main/apps/txt2geojson.py) is being used to convert the txt files in the google-drive to geojson files to prepare them to download Sentinel-1A data from the Google Data Catalog. 
The usage is :
```
python apps/txt2geojson.py --input_data_dir ./data/gdrive/2_Apr_2022/Paddy_Fields --output_dir ./data/input/gdrive/2_Apr_2022/Paddy_Fields --output_filename 2_Apr_2022_Paddy_Fields.geojson
```