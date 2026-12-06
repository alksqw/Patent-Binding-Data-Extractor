# Patent Binding Data Extractor

![Workflow: Identify patents, then Extract fields, then Review records](docs/workflow.svg)

A Gero hackathon prototype for finding patent records linked to compounds and extracting reported pharmacology into structured fields. The goal is to support curation, not to treat model-generated entries as verified measurements.

## Repository contents

| File | Role |
| --- | --- |
| [SMILES_to_patent_id](SMILES_to_patent_id) | ChEMBL lookup starting from SMILES |
| `Patent_Downloader` | Prototype model-assisted patent lookup and JSON generation |
| [Ending_JUICY](Ending_JUICY) | Prototype extraction of assay fields into CSV |
| [ChEMBL_Handler](ChEMBL_Handler) | Filtering and joining of patent-to-compound mappings in Parquet |
| [patents_data.json](patents_data.json), [filtered_data.parquet](filtered_data.parquet) | Example artifacts |

## What to verify before reuse

Experimental endpoints such as IC₅₀, Kᵢ, Kd, and EC₅₀ are not interchangeable. Verify the patent passage, compound identity, assay, value and units against the source before treating a record as evidence. The scripts use local paths and require configuration; this is not a turnkey package or a validated benchmark.

**Project authors:** [alksqw](https://github.com/alksqw) and [tvakhmenina](https://github.com/tvakhmenina).
