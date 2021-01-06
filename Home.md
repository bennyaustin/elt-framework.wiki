# Overview - ELT Framework
ELT framework is a metadata based reusable and extendable orchestration framework. It  simplifies ingestion and transformation pipelines while providing consistency among different workloads for an Azure modern data platform. This framework is applicable to a modern data platform built using Azure PaaS and specifically for batch ELT. The key component of ELT Framework is a SQL Server Control database which is used in alongside Azure PaaS services like Data Factory pipelines, Databricks Notebooks and Logic apps. 

# ELT Framework Capabilities
* Configurable
* Audit Logs
* Re-run and Retry capability
* Data Source agnostic
* Removes the need for data patching
* Maintains Data Lineage
* A single source of data can be transformed multiple ways
* Requires minimum one-off configuration
* Freedom to build your own ingestion and transformation pipelines
* Switch on, Switch off on demand
* Extendable to add more features
* Capability to integrate with Azure Diagnostics logging

# What ELT Framework is not ? 
This framework is not a
* rules engine
* code generator
* Does not cater for streaming sources.

