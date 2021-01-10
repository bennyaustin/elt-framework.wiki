# Overview
ELT framework is a metadata based reusable and extendable orchestration framework. It  simplifies ingestion and transformation pipelines while providing consistency among different workloads for an Azure modern data platform. This framework is applicable to a modern data platform built using Azure PaaS and specifically for batch ELT. The key component of ELT Framework is a SQL Server Control database which is used in alongside Azure PaaS services like Data Factory pipelines, Databricks Notebooks and Logic apps. 

# ELT Framework Capabilities
* Configurable.
* Data Source Agnostic. Can ingest from databases, REST API, flat files, JSON, XML etc
* Delta Load and Full Loads.
* Re-run and Retry capability.
* Audit Tracking.
* Removes the need for manual data patching.
* Data Lineage.
* One to many Level1 Transformations.
* Many to many Level2 Transformations.
* Switch on, switch off pipelines and transformations on demand.
* Extendable.
* Capability to integrate with Azure PaaS services like Diagnostic Logging.
* Capability to integrate with Azure Diagnostics logging

# What ELT Framework is not ? 
This framework is NOT a
* rules engine
* code generator
* Does not cater for streaming sources.

