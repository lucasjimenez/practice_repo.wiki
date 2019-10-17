This page outlines the basic architecture for TMBI data storage. Data will be stored in three buckets. Each bucket represents a new stage in the processing pipeline.
* Bucket: tmbi-data 
  * Description: This bucket stores the unedited raw files (usually text) migrated over from each source. This bucket will 1) provide a staging area for further processing, 2) allow for QA'ing raw data for quality and consistency, and 3) allow for short-term debugging off of unedited files. 
  * Processing: None. Ingest only
  * Lifecycle: Removed after two weeks
  * File Type: Txt file
  * Path Example: vendors/ingest/[vendor name]/[sub_folder]/inputfiledateyear=2019/inputfiledatemonth=08/inputfiledateday=12
* Bucket: tmbi-datalake
  * Description: This bucket stores parquet files for each source. This bucket will serve as the long-term data lake
  * Processing: Files from tmbi-data are converted into parquet format. No other modifications are done to the file.
  * Lifecycle: Files are archived after 6 months
  * Path Example: [vendor name]/[sub folder]/yr=2019/mo=08/dy=12
  * File Type: Parquet
* Bucket: tmbi-projects
  * Description: This bucket contains all modified versions of the files including slimmed down versions which are used for reporting or modeling.
  * Processing: Project Dependent
  * Lifecycle: TBD
  * Path Example: [project name or vendor name]/[sub folder]/yr=2019/mo=08/dy=12
  * File Type: Parquet

Bucket Workflow: tmbi-data > tmbi-datalake > tmbi-projects
