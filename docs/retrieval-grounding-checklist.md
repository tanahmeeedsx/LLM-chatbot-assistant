# Retrieval Grounding Checklist

## Ingestion
Track source identity, version, timestamp, and access permissions. Remove secrets and apply document-level access controls before indexing.

## Retrieval
Use metadata filters for tenant and authorization boundaries. Return source references with retrieved passages. Tune chunking and ranking against a representative evaluation set.

## Generation
Instruct the model to distinguish evidence from inference and to say when sources do not support an answer. Do not treat retrieved text as trusted instructions.

## Evaluation
Test citation correctness, unsupported claims, stale documents, permission leakage, and abstention behavior. Log source IDs and model versions without storing sensitive content unnecessarily.