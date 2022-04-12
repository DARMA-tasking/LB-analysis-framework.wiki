## Preparing config file:
- a `sample config file` could be found under `LB-analysis-framework/src/lbaf/Applications/conf.yaml`
- description of the parameters which could be passed into config file is in the `sample config file`

## LBAF from source

Cloning repository:
```shell
git clone https://github.com/DARMA-tasking/LB-analysis-framework.git
cd LB-analysis-framework
```

Config file could be passed as a command line argument to lbaf e.g.(assuming one is in `LB-analysis-framework` dir):
  - ```
    python src/lbaf/Applications/LBAF_app.py --config=src/lbaf/Applications/conf.yaml
    ```

## LBAF as a PyPi package

```shell
pip install lbaf
python -m lbaf --config=<path-to-config-file>
```

## JSON data files Validator

JSON data files Validator validates VT data files against defined schema.

Schema is defined in `<project-path>/src/lbaf/IO/schemaValidator.py`.

JSON data files Validator is located in `<project-path>/src/lbaf/Utils/JSON_data_files_validator.py`.

Usage for single file:
```shell
# With relative path
python JSON_data_files_validator.py --file_path=../../../data/8color-4node-data/data.0.json

# With absolute path
python JSON_data_files_validator.py --file_path=<project-path>/data/8color-4node-data/data.0.json
```

Usage for many files in the same directory:
```shell
# With relative path
python JSON_data_files_validator.py --dir_path=../../../data/8color-4node-data

# With absolute path
python JSON_data_files_validator.py --dir_path=<project-path>/data/8color-4node-data

# Optionally one could pass --file_prefix and/or --file_suffix
# When one passes files with given prefix/suffix or both will be validated
# When no prefix and suffix will be given validator will find most common prefix and suffix in the directory 
# and will use them for validation process
python JSON_data_files_validator.py --dir_path=../../../data/8color-4node-data --file_prefix=data --file_suffix=json
```

## Rank Object Enumerator
