# Azure Modern Data Platform
A typical Azure Modern Data Platform implementation as shown below which will be used to explain the basic concepts of the ELT Framework.
![Azure Modern Data Platform](https://github.com/bennyaustin/elt-framework/blob/main/pictures/Azure%20Modern%20Data%20Platform.png)

# Definition and Instance concepts
**Definition:** In the ELT framework, a definition refers to a one-time metadata configuration, such as IngestDefinition for ingestion, L1TransformDefinition for Level 1 transformation, and L2TransformDefinition for Level 2 transformation. 

**Instance:** Each execution of a definition generates an instance (e.g., IngestInstance, L1TransformInstance, L2TransformInstance) used for tracking, auditing, data lineage, and re-runs.

# Ingest Definition
**IngestDefinition** configures data loading from various source systems into the Raw/Landing zone of a Datalake. Sources can be cloud-based, on-premises, or manually uploaded (e.g., third-party data) and include databases, flat files, REST APIs, XML/FetchXML, JSON, and other batch data sources. Data first lands in the Raw zone, such as Azure Data Lake Gen2 Storage (ADLS), maintaining its original granularity and format. This zone serves as cost-effective storage, aiding processing pipelines without directly accessing the source system, which is useful for re-runs, decommissioned sources, and separating transformations from ingestion. Folders in the Raw zone are typically partitioned by Source/Entity/Year/Month/Day. File formats from APIs and external files are preserved (e.g., JSON, XML), while data from databases is stored in parquet format when possible. Raw data can then be transformed for downstream use, including Machine Learning (ML) workloads. 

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







