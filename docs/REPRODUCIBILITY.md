# Reproducibility and setup notes

This document describes the supplied research stack without changing the original experimental records.

## 1. Data and PLC layer

Restore `SQL/TESIS_DATABASE.bak` as `TESIS_DATABASE`. The n8n queries and Node-RED flow refer to `dbo.Variables_NodeRed`. The backup is retained because it is a research deliverable, even though `.bak` files are often excluded from ordinary source-code repositories.

The TIA Portal material targets the research PLC program and includes exported PDF documentation for the program blocks, data block, and default tag table. Open the project with TIA Portal V19 and connect it to an appropriate S7-1500/PLCSIM Advanced environment. Factory I/O and Siemens software are external commercial dependencies and are not included.

## 2. Node-RED layer

Import `NodeRed/NODERED.json` and install the module versions declared by the flow:

- `node-red-contrib-s7` 3.1.3
- `node-red-contrib-mssql` 0.0.7

Configure the S7 endpoint and SQL connection locally. The public export deliberately uses `192.0.2.10`, an IANA documentation address, and `YOUR_SQL_SERVER\\YOUR_INSTANCE`. SQL authentication material belongs in Node-RED's credential store and is not part of the repository.

The mapping function reads 57 integer values from DB29 beginning at byte offset 0 and constructs a row for insertion into `dbo.Variables_NodeRed`. See `VARIABLE_DICTIONARY.md` for the preserved order.

## 3. n8n layer

Import the ten JSON files from `N8N Workflows/`. A practical import order is:

1. `Agente Correos.json` and `Agente Graficos.json`.
2. The six specialized/general analysis agents.
3. `BASELINE_TESIS_Agente_Unico_n8n.json`.
4. `Supervisor Core.json`.

After import:

1. Create Google Gemini, Microsoft SQL Server, and Gmail OAuth2 credentials as required.
2. Assign those credentials to the corresponding nodes.
3. Open every **Execute Workflow** node and select the correct imported workflow by name.
4. Let n8n generate local workflow, version, instance, tag, and webhook identifiers.
5. Confirm database names and authorized columns before enabling any workflow.
6. Keep workflows inactive until the local credential and routing checks pass.

The placeholder email `tesisbot-operator@example.org` is non-operational. Replace it only inside the local deployment when email delivery is needed.

## 4. Web interface

`HTML/index.html` posts a JSON object containing `message` to the configured n8n webhook and displays the returned `reply` and optional `chartUrl`. The included endpoint is a local-development value. Serve the directory over HTTP and change `N8N_ENDPOINT` to match the local n8n webhook.

## 5. Experimental evidence

- `Analysis/plantilla_validacion_sistema.xlsx` contains the 29-query validation register and summary formulas.
- `Analysis/TESISBOT_Registro_Simple_2_Hojas.xlsx` contains one recorded interaction per query for the multi-agent architecture and one for the single-agent architecture (58 interactions in total). Its annotation states that the SQL dataset contains 2,635 records.
- `Analysis/Prueba contra fallas.csv` records three fault-injection observations.

These files are preserved as supplied. The publication process did not alter or rescore their scientific contents.

## 6. Sanitization record

The publication copy differs from the research source only in privacy and deployment-specific fields:

- 16 occurrences of one private email address in five Spanish prompt files were replaced with `tesisbot-operator@example.org`.
- The Node-RED PLC endpoint was replaced with `192.0.2.10`.
- The Node-RED SQL host was replaced with `YOUR_SQL_SERVER\\YOUR_INSTANCE`.
- The previously sanitized n8n credential and deployment identifiers remain placeholders.

No research deliverable was removed, and no workflow logic, prompt instruction, experimental query, recorded response, or result was changed.
