# IngestDefintition 
IngestDefintition is a configuration table that specifies how the data is extracted from source systems to raw zone of data lake. Most of the columns in this table is populated by user supplied values usually through initialization scripts.

| **Column**                    | **System/User**|**Description**|**Default**|**Example**|
|:---------------------------|:-------------|:-------------|:-------------|:-------------|
| IngestID                  |S|System generated sequence number that identifies an ingest configuration|||
| SourceSystemName          |U|An easily recognizable code to identify a data source||ERP|
| StreamName                |U|A code to identify a subject area of data within a data source. This could be a table, view, API, file etc that's supplied by data source ||GL|
| SourceSystemDescription   |U|Brief description of the data source and stream||General Ledger|
| Backend                   |U|Repository Type of data source||  On-Premise SQL/Oracle/HTTP API/Drop File|
| DataFormat                |U|Format in which data is available from data source||Table/View/CSV/JSON/OpenHub/Stored Procedure|
| EntityName                |U|Base Table/View/API End Point||Finance.GL or API End Point|
| DeltaName                 |U| Column of Entity that will be used as delta/watermark column. Set to NULL if table needs to be fully ingested every time. This column can be timestamp or running number column||LAST_UPDATED|
| DeltaFormat                 |U|Format string to format the DeltaDate/DeltaNumber in the generated query WHERE clause. See https://docs.microsoft.com/en-us/sql/t-sql/functions/format-transact-sql for format patterns. Set to NULL to use the default format||dd MMM yyyy HH:mm|
| LastDeltaDate             |S/U|The last delta timestamp as updated by the pipeline after successful run. For the first time run, this value must be set by user to an appropriate value such as today or earliest available timestamp. Only applicable if DeltaName is set.||Today|
| LastDeltaNumber           |S/U|Running Number of Entity that will be used as delta/watermark column. Set to NULL if table needs to be fully ingested every time or if the delta column is not a running number||OHREQUID|
| MaxIntervalMinutes        |U|Maximum time range in minutes for which data is extracted. The data is extracted from source for the range from LastDeltaDate to (LastDeltaDate +MaxIntervalMinutes). If not specified the date range for extract is between LastDeltaDate and Now||*1 Day =1440 minutes,Daily Extract *1440/24= Hourly extract|
| MaxIntervalNumber         |U|Maximum number range for which data is extracted. The data is extracted from source for the range from LastDeltaNumber to (LastDeltaNumber +MaxIntervalNumber). If not specified the number range for extract is between LastDeltaNumber and current|||
| DataMapping |U|DataMapping column can be used in 2 ways : (a) To give meaningful name to source column. For E.g to rename SAP German column names to English names. (b) To supply headers to external files that don't have a header.  Follow instructions mentioned here - Azure Data Factory TabularTranslator column mapping. Specified as a JSON array as per the Microsoft documentation https://docs.microsoft.com/en-us/azure/data-factory/copy-activity-schema-and-type-mapping#explicit-mapping||E.g 1 - To rename columns:[{ "source": { "name": "UCINSTALLA" }, "sink": { "name": "InstallationNumber" } }, { "source": { "name": "DIVISION" }, "sink": { "name": "Division" } } ] E.g 2 - To supply headers:[{"source":{"ordinal":1},"sink":{"name":"NMI"}},{"source":{"ordinal":2},"sink":{"name":"SUPPLY_SUBSTATION_FULL_NUMBER"}}]|
| SourceFileDropFileSystem  |U|File System/Container where the external data files are uploaded in data lake             ||drop|
| SourceFileDropFolder      |U|Folder within the File System/Container where the external data files are uploaded in data lake||budget/YYYY/MM/DD|
| SourceFileDropFile        |U|external data file name||budget_YYYYMMDD.csv|
| SourceFileDelimiter       |U|Column separator if the external file is CSV, TXT or tab separated. Not applicable for JSON, Parquet, ORC, XML files|||,|
| SourceFileHeaderFlag      |U|Flag (1/0) to indicate if the external file has a header. Header=1, No Header=0||1|
| SourceStructure           |U|Azure Data Factory parameter to define exactly what columns to pull from an ADF dataset if you don't want to extract all columns from an entity. Specified as a JSON array as per ADF documentation for alternate schema mapping https://docs.microsoft.com/en-us/azure/data-factory/copy-activity-schema-and-type-mapping||tbc but of the format [{"name":"column1_name","type":"column1_datatype"},{"name":"column2_name","type":"column2_type"}]|
| DestinationRawFileSystem  |U|File System/Container where the ingested data is uploaded as files in raw zone of data lake             ||raw|
| DestinationRawFolder      |U|Folder where the ingested data is uploaded as files in raw zone of data lake             ||erp/gl/YYYY/MM|
| DestinationRawFile        |U|Name of ingested file in raw zone||erp_gl_YYYYMMDD_HH_GUID.parquet|
| RunSequence               |U|User supplied value that determines the sequence in which the pipelines will be run within a SourceSystemName. If none specified the default value will push this workload to back of queue|100|1|
| MaxRetries                |U|Maximum number of times a failed pipeline will try to re-run before it gives up.          ||3||
| ActiveFlag                |U|Flag to activate/deactivate the pipeline. Active=1, De-Active=0||1|
| L1TransformationReqdFlag  |U|Flag to indicate whether a Level 1 Transformation is required. Required=1, Not Required=0             |||1|
| L2TransformationReqdFlag  |U|Flag to indicate whether a Level 1 Transformation is required. Required=1, Not Required=0|||0|
| DelayL1TransformationFlag |U|Flag to indicate whether the Level 1 Transformation of data is done as part of ingestion or delayed and done in another schedule|||1|
| DelayL2TransformationFlag |U|Flag to indicate whether the Level 1 Transformation of data is done as part of ingestion or delayed and done in another schedule|||1|
| CreatedBy                 |S|User who created this record|LoginID||
| CreatedTimestamp          |S|Timestamp of record creation|Now||
| ModifiedBy                |S|User who updated this record|LoginID||
| ModifiedTimestamp         |S|Timestamp of record update|Now||