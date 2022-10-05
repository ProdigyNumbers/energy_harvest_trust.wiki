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
3. The outputs of the conversion can also be found in the `data/input/gdrive` directory and is present in the GCP machine
A separate `config.json` file was created in each of the subdirectories in `data/input/gdrive`. The layout is illustrated below
![image](https://user-images.githubusercontent.com/3961761/169756665-db0dfd54-cb3f-4937-b21d-8b248f4e0062.png)

4. We also observe from our experiments that there is a relationship between orbit and polarization in the data present:
- If the orbit is `DESCENDING` then polarizations `VV` and `VH` are present
- If the orbit is `ASCENDING` then the polarization bands `HH` and `HV` are present. 
In this I believe that both `VH` and `HV` bands are potentially the bands which give us the right signal. 

5. The setup is now complete to run the code for [batch_retrieve_images.py](https://github.com/ProdigyNumbers/energy_harvest_trust/blob/main/apps/batch_retrieve_images.py), the usage is the following:
```
poetry shell
python src/apps/batch_retrieve_images.py --input_data_dir ./data/input/gdrive/2_Apr_2022/Paddy_Fields/2_Apr_2022_Paddy_Fields.geojson --config ./data/input/gdrive/2_Apr_2022/Paddy_Fields/config.json

```
The script at the moment works well on the local development machine but not the GCP virtual machine. The environment needs to be fixed on the GCP machine for the download to complete.

