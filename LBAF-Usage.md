## Preparing config file:
- a `sample config file` can be found under `LB-analysis-framework/config/conf.yaml`
- a description of the parameters which could be passed into config file is in the `sample config file`

## LBAF from source

The LBAF is available from source only now. It requires [Python 3.8](https://www.python.org/downloads/) to run.

Cloning repository:
```shell
git clone https://github.com/DARMA-tasking/LB-analysis-framework.git
cd LB-analysis-framework
```
Currently, the only working version of Python is 3.8. This is due to the compatibility of used packages.

Make sure you have all required Python packages installed with:
```shell
pip install -r requirements-3.8.txt
```

Requirements are divided into `LBAF dependencies` and `LBAF testing`.

`LBAF dependencies` are needed in order to LBAF to work.

`LBAF testing` are needed for testing purposes.

Config file could be passed as a command line argument to lbaf e.g. (assuming one is in `LB-analysis-framework` dir):
  - ```
    python src/lbaf/Applications/LBAF_app.py -c config/conf.yaml
    ```

## LBAF as a PyPi package

```shell
pip install lbaf
python -m lbaf -c <path-to-config-file>
```

## JSON data files Validator

JSON data files Validator validates VT data files against defined schema.

Schema is defined in VT's [`JSON_data_files_validator.py`](https://raw.githubusercontent.com/DARMA-tasking/vt/develop/scripts/JSON_data_files_validator.py), which can be loaded using `JSON_data_files_validator_loader.py`.

```shell
python <project-path>/src/lbaf/Applications/JSON_data_files_validator_loader.py`
```

This will load `JSON_data_files_validator.py` into `<project-path>/src/lbaf/imported`.

Usage for single file:
```shell
# With relative path
python JSON_data_files_validator.py --file_path=../../../data/nolb-8color-16nodes-data/data.0.json

# With absolute path
python JSON_data_files_validator.py --file_path=<project-path>/data/nolb-8color-16nodes-data/data.0.json
```

Usage for many files in the same directory:
```shell
# With relative path
python JSON_data_files_validator.py --dir_path=../../../data/nolb-8color-16nodes-data

# With absolute path
python JSON_data_files_validator.py --dir_path=<project-path>/data/nolb-8color-16nodes-data

# Optionally one could pass --file_prefix and/or --file_suffix
# When one passes files with given prefix/suffix or both will be validated
# When no prefix and suffix will be given validator will find most common prefix and suffix in the directory 
# and will use them for validation process
python JSON_data_files_validator.py --dir_path=../../../data/nolb-8color-16nodes-data --file_prefix=data --file_suffix=json
```

## Rank Object Enumerator
