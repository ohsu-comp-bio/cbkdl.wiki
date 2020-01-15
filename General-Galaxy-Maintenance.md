# Cleanup Datasets <a name="clean_datasets"></a>
## Switch to galaxyuser and activate environment
```
ssh galaxy
sudo su - galaxyuser
. /galaxy/.venv/bin/activate
```

## Delete Userless Histories
```
python cleanup_datasets.py -r -1 config/galaxy.ini
```
## Purge Deleted Histories
```
python cleanup_datasets.py -r -2 config/galaxy.ini
```
## Purge Deleted Datasets
```
python cleanup_datasets.py -r -3 config/galaxy.ini
```
## Purge  Library Folders
```
python cleanup_datasets.py -r -4 config/galaxy.ini
```
## Purge Deleted Libraries
```
python cleanup_datasets.py -r -5 config/galaxy.ini
```
##  Delete and Purge Datasets
```
python cleanup_datasets.py -r -6 config/galaxy.ini
```

For more info, see [docs](https://galaxyproject.org/admin/config/performance/purge-histories-and-datasets/)