# mtk-log-util
My personal mtkclient wrapper for getting bootloader or kernel logs from a mediatek device

This script extracts `expdb` partition/`pstore` memory region and extracts ASCII strings from them.

## Installing
This project has to be cloned with `--recurse-submodules` in order to fetch the [mtkclient](https://github.com/bkerler/mtkclient) repo
```shell
git clone https://github.com/chkndrp/mtk-log-util --recurse-submodules
```

There are basically no python requirements besides the ones coming from [mtkclient](https://github.com/bkerler/mtkclient/blob/main/requirements.txt)
```shell
# requirements.txt is a symlink to mtkclient/...
pip install -r requirements.txt
```

If you haven't already, i recommend following the [mtkclient setup instructions](https://github.com/bkerler/mtkclient/blob/main/README-INSTALL.md) first, otherwise you won't get far with this project

## Usage
```
usage: logutil.py [-h] [--mtkclient-args ARGS] [--pstore-address HEX] [--pstore-size HEX] [--auto-detect-pstore] [--dont-peek-via-da] {expdb,pstore} filename

mtk-log-util - mtkclient wrapper for getting bootloader or kernel logs from a mediatek device

positional arguments:
  {expdb,pstore}        Choose extraction method: expdb (partition) or pstore (memory)
  filename              Output file to save ASCII strings

options:
  -h, --help            show this help message and exit
  --mtkclient-args ARGS
                        Extra mtkclient arguments (default: None)
  --pstore-address HEX  Pstore memory address (fallback: 0x48090000) (default: None)
  --pstore-size HEX     Pstore memory size (fallback: 0xe0000) (default: None)
  --auto-detect-pstore  Auto-detect pstore address and size from expdb partition (pstore only) (default: False)
  --dont-peek-via-da    Don't do a peek via Download Agent (use in case of issues) (pstore only) (default: True)
```

## Basic Examples
Extracting `pstore` memory region. Will work only if DRAM was not cleared (eg. after panic)
```shell
python logutil.py pstore pstore.txt
```

Extracting `preloader`/`tee`/`lk` logs. Will work only if the partition exists
```shell
python logutil.py expdb expdb.txt
```

## Auto-detecting the pstore region
The pstore address and size can vary between devices. Use `--auto-detect-pstore`
to extract the `expdb` partition and search it for `pstore_addr` and
`pstore_size` values. Any values found are used for the pstore memory read.

```shell
python logutil.py pstore pstore.txt --auto-detect-pstore
```

If either value is not found, its default is used (address `0x48090000`,
size `0xe0000`). Detection also falls back to both defaults if `expdb` cannot
be extracted or read. You can provide `--pstore-address` and/or `--pstore-size`
to override the detected value for either field.

## Notes
This script does not take `pstore` compression into account, 
and might result in the first half of the data being corrupted if enabled.

## Requirements
- Python 3.11 or newer
- Cloning with `--recurse-submodules` to fetch [mtkclient](https://github.com/bkerler/mtkclient) repo
- Installed [mtkclient requirements](https://github.com/bkerler/mtkclient/blob/main/requirements.txt) 
and followed the [setup instructions](https://github.com/bkerler/mtkclient/blob/main/README-INSTALL.md)
