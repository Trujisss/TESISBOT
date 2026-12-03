# A Domain-Restricted Multi-Agent Text-to-SQL Architecture for Natural-Language Operational Analytics in Smart Manufacturing

TESISBOT is a research prototype for natural-language operational analytics over a simulated smart-manufacturing line. It connects industrial automation, data acquisition, a Microsoft SQL Server historian, and a domain-restricted multi-agent Text-to-SQL layer. The repository preserves the implementation and experimental materials associated with the study, including the original Spanish prompts and queries.

## Architecture

```text
Factory I/O
    -> Siemens S7-1500 / PLCSIM Advanced
    -> Node-RED
    -> Microsoft SQL Server
    -> n8n
    -> TESISBOT web interface and agent responses
```

The n8n implementation uses a supervisor to route questions to specialized agents for conveyors, robots, classifiers, palletizing, stackers, and general plant analysis. Separate workflows provide chart and email functions. A single-agent workflow is included as the experimental baseline.

## Repository contents

| Path | Contents |
| --- | --- |
| `Analysis/` | Experimental workbooks and the fault-detection test CSV. |
| `Factory IO Program/` | Factory I/O production-line scene created for the research prototype. |
| `HTML/` | Lightweight browser chat interface and image asset. |
| `N8N Workflows/` | Ten sanitized n8n workflow exports: supervisor, specialized agents, support workflows, and the single-agent baseline. |
| `NodeRed/` | Node-RED flow for reading the S7 data block and inserting observations into SQL Server. |
| `Prompts N8N/` | Original Spanish prompt materials used during system development. |
| `SQL/` | SQL Server backup containing the research database snapshot. |
| `Tia Portal Program/` | TIA Portal V19 project materials and exported PLC block/tag documentation. |
| `docs/` | Reproduction guidance and the evidence-based variable dictionary. |

## Experimental scope represented in the repository

The analysis workbook records 29 original queries for each of two architectures (multi-agent and single-agent), yielding 58 recorded interactions in the supplied comparison. The query set covers functional behavior, semantic robustness, ambiguity handling, and security-oriented requests. A workbook annotation identifies the SQL snapshot as containing 2,635 records; this repository reports that supplied metadata and does not reconstruct or rescore absent executions.

The prompt files and experimental questions are intentionally retained in Spanish. Prompt development versions are not exhaustively linked to every recorded execution, so the repository should not be interpreted as a complete run-by-run provenance ledger. Results are provided as recorded by the researcher and have not been recomputed for this publication.

## Requirements

- Factory I/O for the included scene.
- Siemens TIA Portal V19, an S7-1500-compatible environment, and PLCSIM Advanced for the PLC project.
- Node-RED with `node-red-contrib-s7` 3.1.3 and `node-red-contrib-mssql` 0.0.7.
- Microsoft SQL Server and a tool capable of restoring a `.bak` database backup.
- n8n with the node types used by the exported workflows.
- Google Gemini credentials for the language-model nodes.
- Gmail OAuth2 credentials only if the optional email workflow is used.
- A local web server or browser environment for `HTML/index.html`.

Commercial products are required to open some project files but are not distributed in this repository. Their respective vendors' license terms apply.

## Quick start

1. Restore `SQL/TESIS_DATABASE.bak` to a SQL Server database named `TESIS_DATABASE`. Confirm that `dbo.Variables_NodeRed` is available.
2. Open the TIA Portal project, configure an S7-1500 or PLCSIM Advanced target, and load the included Factory I/O scene. Adapt device mappings to the local installation as needed.
3. Import `NodeRed/NODERED.json`. Replace the documentation-only PLC address `192.0.2.10` and SQL Server placeholder `YOUR_SQL_SERVER\\YOUR_INSTANCE` with local values. Configure SQL credentials in Node-RED's credential store; credentials are not embedded in the export.
4. Import the JSON files in `N8N Workflows/`. Create and assign Google Gemini, Microsoft SQL Server, and Gmail OAuth2 credentials as applicable.
5. In every n8n **Execute Workflow** node, reselect the imported target workflow. Allow n8n to generate local workflow, version, instance, tag, and webhook identifiers. Replace `tesisbot-operator@example.org` if an operational email recipient is required.
6. Update `N8N_ENDPOINT` in `HTML/index.html` if n8n is not available at the included local development endpoint, then serve the `HTML/` directory.

Detailed notes are available in [`docs/REPRODUCIBILITY.md`](docs/REPRODUCIBILITY.md). The PLC-to-SQL variables are listed in [`docs/VARIABLE_DICTIONARY.md`](docs/VARIABLE_DICTIONARY.md).

## Security and publication sanitization

The n8n exports contain placeholder references rather than real credential IDs, secrets, API keys, workflow IDs, instance IDs, tag IDs, or webhook IDs. All workflows remain inactive after sanitization. For this public copy, a private email address in five prompt files was replaced with `tesisbot-operator@example.org`; the Node-RED PLC address and local SQL Server host name were replaced with documentation placeholders. No scientific result, query, response, workflow connection, or agent logic was altered.

Do not commit n8n user data, Node-RED credential files, `.env` files, tokens, database passwords, or OAuth material. The root `.gitignore` blocks common local secret and cache files.

## Reproducibility boundaries

- Hardware and commercial-software behavior depends on local versions, licenses, network configuration, and simulator settings.
- Exported workflows require credentials and cross-workflow links to be rebound after import.
- The SQL backup is a point-in-time research snapshot, not a portable SQL migration script.
- The recorded workbooks are evidence artifacts; they are not an automated benchmark harness.
- The available materials do not provide exhaustive provenance linking every prompt revision, database state, model configuration, and execution.


## Citation and archival record

This repository provides the implementation and supporting
research materials associated with the manuscript:

**A Domain-Restricted Multi-Agent Text-to-SQL Architecture
for Natural-Language Operational Analytics in Smart Manufacturing**

The research materials were archived on Zenodo from
GitHub release `v1.0.0`.

**Version DOI:** https://doi.org/10.5281/zenodo.24705801

The experimental workbooks preserve the original
experimenter-assigned response classifications.
These classifications were not independently validated
using a uniform assessment rubric and are not used
as validated semantic-accuracy estimates in the
revised manuscript.

The archived process-loss experiments are historical
exploratory records and are not included in the
reported experimental evaluation.

## License status

No open-source or open-data license has been assigned.
Public availability on GitHub does not automatically
grant reuse or redistribution rights. Licensing remains
subject to confirmation by the relevant copyright holders.
