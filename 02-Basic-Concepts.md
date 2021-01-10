# Azure Modern Data Platform
A typical Azure Modern Data Platform implementation as shown below which will be used to explain the basic concepts of the ELT Framework.
![Azure Modern Data Platform](https://github.com/bennyaustin/elt-framework/blob/main/pictures/Azure%20Modern%20Data%20Platform.png)

# The concept of Definition and Instance
* The ELT framework has the concept of **definition** for any one-time metadata configuration. For instance, IngestDefinition defines the metadata configuration for Ingestion. Likewise L1TransformDefinition and L2TransformDefinition defines the configuration for Level 1 and Level 2 Transformation.
* Each execution of a definition creates an **Instance**. The instance is used for tracking, audit, data lineage and re-runs. For instance an execution of IngestionDefinition creates a IngestInstance. Likewise an execution of L1TransformDefinition and L2TransformDefinition creates an L1TransformInstance and L2TransformInstance respectively.

# Ingest Definition
IngestDefinition defines all the configuration required to load data from source systems into Raw/Landing zone of Datalake. The source systems either be on cloud, on-premises or manually uploaded (like data purchased from 3rd party). The source systems could be databases, flat files, REST APIs, XML/FetchXML, JSON, pretty much any batch data source.
Data from source systems first drops in the Landing/Raw zone. The raw zone could be Azure Data Lake Gen2 Storage (ADLS). Here the data is stored in same granularity and format as it was received from the source system. Once data lands in this zone, it serves as cost effective storage and helps processing pipelines without hitting the source system directly. This is especially useful for instances like re-runs after failure, source system was decommissioned, uncoupling transformations from ingestion. The folders in raw zone are usually partitioned in Source/Entity/Year/Month/Day format. The file formats will be preserved if data is extracted from API’s (usually JSON or XML) and external files. For data extracted from enterprise and cloud databases, the files will be stored in parquet format where possible. From here, the raw data can be transformed in more than one way for downstream consumption. Machine Learning (ML) workloads source their data from raw zone. Azure Data Lake Storage supports 
* Role-based access control (RBAC) based on your AD groups.
* Life cycle management for cost control by defining rules to move less frequently used files to cooler tiers (cost optimization)
* Event based Triggers. This means pipelines can be triggered as soon as an external file is available instead of polling or time base trigger. 
![Ingest Definition](https://github.com/bennyaustin/elt-framework/blob/main/pictures/Azure%20Modern%20Data%20Platform%20-%20Ingest%20Definition.png)

## Source System
Within the context of ELT Framework, Source System refers to any input data source. E.g. ERP, Fleet Management, Historian, Enrolment System etc.

## Stream
Within the context of ELT Framework, Stream refers to an entity within the source system. For e.g. a table/view, REST API end point or a flat file within the source system

# Ingest Instance
An execution of Ingestion Pipeline using the Ingest Definition will create a Ingest Instance record. The Ingest instance record will have the following data points
* Date/Number range of Ingestion
* Reload flag
* Ingestion status
* Destination details of Raw file (container, folder and file)
* Duration for which the pipeline ran
* Audit data points
* Lineage data points

# L1 Transform Definition
Once the data is ingested, it is available in Raw zone of data lake. From the raw zone, the data can be transformed in more than one way using compute like Databricks notebooks. The result of the transformation can be stored in Trusted zone. The Level 1 TransformDefinition, defines the input path from Raw Zone, the Destination path in Trusted Zone, the destination in DW (if applicable) and the notebook used in the transformation.
Trusted/Structured zone of the data lake is where the data from raw zone is enriched by the processing pipelines. This layer could also be Delta Lake. The granularity of the data is still maintained the same as their corresponding source in this zone. Data is stored in parquet format in this zone. Some examples of data enrichment are:
* De-duplication.
* Removing leading and trailing spaces from strings.
* Merge/Upserts of existing data with newer version.
* Converting UTC dates to local time zone.
* Standardizing of timestamp formats for e.g. conversion of Julian dates
* Flattening of JSON and XML files.
* Adding headers to files with no headers.
* English translation of column names for instance SAP column names are usually in German.
* Removing system columns from source data
* SCD patterns.

![L1 Transform Definition](https://github.com/bennyaustin/elt-framework/blob/main/pictures/Azure%20Modern%20Data%20Platform%20-%20L1%20Transform%20Definition.png)

# L1 Transform Instance
An execution of L1Transformation Pipeline using the L1TransformDefinition will create a L1 Transform Instance record. The Ingest instance record will have the following data points. 
* Reload flag
* Transformation status
* Details of Raw and Transformed file (container, folder and file)
* DW Table or Delta Lake Table where the transformed output is available
* Duration for which the pipeline ran
* Audit data points
* Lineage data points

# L2 Transform Definition
Level 2 transformation is where data loses it granularity through application of specific business rules. L2 Transformations can be defined to use the source as either Raw Zone or Trusted Zone or a table in DW. Typical transformations in this layer are:
* Aggregation
* Pivot/Un-Pivot
* Redaction
* Consolidation
* Data mash-up from different source systems
* Snapshots
* Post processing
* Fact and Dim


![L2 Transform Definition](https://github.com/bennyaustin/elt-framework/blob/main/pictures/Azure%20Modern%20Data%20Platform%20-%20L2%20Transform%20Definition.png)

# L2 Transform Instance
An execution of L2Transformation Pipeline using the L1TransformDefinition will create a L2 Transform Instance record. The Ingest instance record will have the following data points
* Reload flag
* Transformation status
* Details of Raw and Transformed file (container, folder and file)
* DW Table or Delta Lake Table where the transformed output is available
* Duration for which the pipeline ran
* Audit datapoints
* Lineage data points







