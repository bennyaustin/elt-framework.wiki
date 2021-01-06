|Proc Name| Description|
|:--------|:----------|
|[ELT].[GetIngestDefinition]|	Retrieves Ingest definition parameters for a given source System, Site and Stream. Also returns the SQL to be executed taking into consideration the delta column. This stored proc is  used in ADF lookups which has a limitation of 5000 records and 2MB. So this stored proc returns the first 3000 records.|
|[ELT].[GetIngestDefinition_FileDrop]|	Generic Stored Procedure to be used for File Drop Pipelines instead of the [ELT].[GetIngestDefinition] procedure which is relevant for database ingest pipelines.|
|[ELT].[InsertIngestInstance]|	Creates an Ingest Instance record when the ingest pipeline begins execution|
|[ELT].[UpdateIngestDefinition]|Updates Ingest definition table with the last status and timestamps after an instance completes execution.|
|[ELT].[UpdateIngestInstance]|	Updates the Ingest Instance record when the ingest pipeline completes execution.|
|[ELT].[GetTransformDefinition]|	Retrieves L1Transform definition parameters for a given ingestion ID.|
|[ELT].[GetTransformInstance]|	Retrieves a list of L1Transform instance for an ingestion ID|
|[ELT].[InsertTransformInstance]|Creates a L1Transform Instance record based on Transform definition|
|[ELT].[UpdateTransformDefinition]|Updates the L1Transform definition record at the completion of a transformation instance with last status and timestamps.|
|[ELT].[UpdateTransformInstance]|Updates a L1Transform Instance record at the beginning and completion of transformation.|
|[ELT].[GetTransformDefinition_L2]|Retrieves L2Transform definition parameters for a given ingestion ID.|
|[ELT].[InsertTransformInstance_L2]|Creates a L2Transform Instance record based on Transform definition|
|[ELT].[GetTransformInstance_L2]|Retrieves a list of L2Transform instance for an ingestion ID|
|[ELT].[UpdateTransformInstance_L2]|Updates a L2Transform Instance record at the beginning and completion of transformation.|
|[ELT].[UpdateTransformDefinition_L2]|Updates the L2Transform definition record at the completion of a transformation instance with last status and timestamps.|
