# AGENTS.md — SimCondCompress

## Mission

Develop and evaluate a scientific-data compression method that uses PALM simulation inputs as decoder-available side information to compress large PALM outputs more efficiently.

## Core Semantics

Default target to compress:

- PALM output data.

Default side information:

- PALM Dynamic Driver;
- PALM Static Driver.

Do not silently redefine the target as WRF output or the side information as raw WRF data.

## Read First

Before implementing a neural model:

1. Read `README.md`.
2. Inspect the real Dynamic Driver, Static Driver, and PALM Output files.
3. Document their variables, dimensions, units, grids, timestamps, and alignment rules in `docs/data_relationship.md`.
4. Establish direct-compression baselines.
5. Run a simple non-DL conditional residual experiment.

## Non-negotiable Rules

- Do not assume input-conditioned residuals compress better; prove it.
- Do not start with a complex autoencoder.
- Never compare compression ratios under inconsistent error constraints.
- Count all necessary metadata and model artifacts when discussing practical storage cost.
- Decoder may only use information that is realistically available at decompression time.
- Dataset splits must avoid temporal, spatial, and case leakage.
- Keep the first codec simple and reproducible.
- Prefer a mature backend compressor before inventing a custom entropy coder.
- Record encode/decode throughput and memory, not only compression ratio.
- Large NetCDF files and checkpoints should not be committed by default.

## Priority Order

1. Data relationship inspection
2. Baseline compressors
3. Simple input-conditioned predictor
4. Residual compressibility analysis
5. Conditional ML/DL predictor
6. Codec integration
7. Overhead evaluation
8. Generalization
9. Paper experiments

## Definition of Done for First Milestone

The first milestone is complete only when the repository contains:

- a data-relationship document;
- an alignment pipeline;
- at least one direct-compression baseline;
- one simple conditional predictor;
- original-vs-residual statistics;
- a fair compression-ratio comparison under fixed error bounds;
- a written go/no-go decision on the central hypothesis.

Do not start architecture search before this milestone is complete.
