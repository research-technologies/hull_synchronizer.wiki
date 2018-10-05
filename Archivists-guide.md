# Archivists guide

## Generate FILES.csv

FILES.csv provides the synchronizer with a full list of files to be processed, along with the filesize and (optionally) a checksum. There is a windows batch script available to automate the creation of FILES.csv. 

Download the script to your PC: [directory_csv.bat](https://raw.githubusercontent.com/research-technologies/hull_synchronizer/ab77dbbe63a6cd6a711d88e92a13ad715129b9c1/app/assets/directory_csv.bat) 

Double-click on the script and follow the instructions provided.

FILES.csv will be written into your chosen folder, and will be submitted with your deposit.

## Prepare DESCRIPTION.csv

@todo info about required column headings

@todo info about generating from assetbank and sharepoint, and downloading a template


## Structure the deposit

Structure your deposit as follows:

```
deposit-folder
├── data-file
├── an-other-data-file
├── data-folder
|   ├── data-file
|   └── an-other-data-file
├── an-other-data-folder
|   ├── a-child-data-folder
|   |   └── data-file
|   └── data-file
├── submissionDocumentation
|   ├── source-metadata.xsls
|   ├── an-admin-file
|   ├── an-other-admin-file
├── metadata
|   ├── DESCRIPTION.csv
|   └── an-other-metadata-file 
└── FILES.csv
```

`FILES.csv` and `DESCRIPTION.csv` MUST be present. They MAY be placed within a folder called `metadata`.

## Transfer the deposit for processing

### With Box

Share the `deposit-folder` with the box user.

### With Box and FTP

If your deposit is *to big for box*. Prepare the deposit as follows ... @todo