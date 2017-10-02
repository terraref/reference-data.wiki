## Data products

### Environmental Logger

* Remove variables beginning in `raw_` from the environmental logger netcdf files 
* exclude wavelength from geostreams dataset

### Lemnatec Metadata

https://github.com/terraref/reference-data/issues/176

* use controlled vocabularies, e.g. as described in https://github.com/terraref/sensor-metadata/blob/master/README.md
  * provide dictionary for metadata fields
* add url link to managements from experiment_metadata field (??) similar to `select * from managements where treatment_id in (select id from treatments join traits join sites join experiments where experiments.name = ....)`

## Protocols

### Submitting an extractor

* Pull requests
* Tests
* Protocol
* quality statement
