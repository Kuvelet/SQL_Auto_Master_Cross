# Parts Cross-Reference System

A SQL Server transformation that organizes manufacturer and competitor part numbers around a company's own part identifiers. It produces a **Master Cross** table so that sales and catalog teams can see the available reference numbers together when identifying parts and responding to customer inquiries.

The project addresses a specific aftermarket parts workflow: a customer may request a part using an original manufacturer's number or a competitor's number, while the company uses a different internal identifier.

## The business problem

In the replacement parts industry, the same company part can be associated with several external identifiers. An **OEM** number identifies a part in an original equipment manufacturer's numbering system; other aftermarket suppliers have their own numbers.

Sales teams receiving an **RFQ**, or request for quotation, need to connect the customer's number to the company's catalog. When reference numbers are stored as separate records, reviewing all the relationships for one part involves gathering entries across brands.

The goal of this project is to turn those existing relationships into a consistent lookup structure. The source relationships remain the basis for the result.

## What I built

I developed a stored procedure that transforms a row-based reference table into a wide Master Cross table.

Each input row identifies a company part, a reference brand or type, and that brand's part number. The output gives each configured brand its own column, places related reference numbers alongside the company identifier, and leaves unavailable brand references empty.

The documented example includes a company part with several BERU and OEM references but only one ACDelco reference. The transformation retains the multiple references across output rows while repeating the single reference where it belongs. It does not arbitrarily select one number and discard the others.

| Before | After |
| --- | --- |
| Separate records for each company part, brand, and crossing number | Company part identifiers with dedicated reference columns |
| Multiple records for a brand dispersed through the input | Multiple output rows retaining their combinations |
| A brand may have no record for a particular part | Its output column remains null |

A **cross-reference** here means a relationship already recorded in the source data. The procedure organizes those relationships; it does not independently establish engineering interchangeability.

## How it works

1. **Read the source references.** The procedure expects a table containing the internal part identifier, reference type, and external part number.
2. **Separate references by brand.** Common table expressions select the rows belonging to each configured brand or reference type.
3. **Combine them by company part.** A chain of full outer joins brings those groups together. This retains parts even when they appear in only some reference groups.
4. **Retain the available combinations.** Where a part has several numbers in multiple groups, the joins produce their combinations rather than reducing them to one value.
5. **Rebuild the output.** The procedure drops the previous Master Cross table and creates a new table from the combined result.

The transformation is contained in one T-SQL stored procedure. The resulting table can support reference lookup and further catalog queries.

## Technologies and design

| Technology or technique | Role |
| --- | --- |
| Microsoft SQL Server | Stores the source references and generated Master Cross table |
| T-SQL stored procedure | Encapsulates the transformation and table refresh |
| Common table expressions | Make the selection for each reference type explicit |
| Full outer joins and `COALESCE` | Retain partially populated brand coverage and recover the company identifier across joined groups |
| CSV | Provides the anonymized source-data artifact included in this repository |

The design favors an explicit set of brand columns, matching the intended reference-table layout. Missing references remain visible as nulls instead of causing the company part to disappear from the output.

The choice to preserve combinations also affects output size: several references in several brands can generate many rows for a single company part. That is part of this procedure's behavior, rather than a one-row-per-part aggregation.

## My contribution

My work centers on the SQL transformation, including the per-brand selections, join structure, handling of missing brand references, and procedure that recreates the output table. I also documented the input and output shapes using anonymized examples.

The input cross-reference relationships are supplied data. This project contributes their restructuring for lookup and quotation workflows.

## Why it matters

The resulting table gives sales and catalog users a common place to inspect the identifiers associated with a company part. It can support matching a customer's requested number to the catalog and reviewing available references across brands.

Those are the purposes of the output. The repository does not establish measured quotation turnaround improvements or independently verified match accuracy.

## Current scope

The published work covers the SQL transformation and an anonymized CSV data artifact. Brand names are explicitly configured in the procedure, so changing the supported set requires updating its selections, joins, and output columns.

The procedure rebuilds its output when executed. Scheduling, a search interface, and validation of the underlying cross-reference relationships are outside the published implementation.

The repository includes worked input and output examples, but no automated test suite or performance benchmarks. Those examples explain the intended shape of the transformation; they are not production validation results.

## Technical review

- [Original SQL and worked transformation](docs/implementation-reference.md#transformation): preserved implementation detail, including the stored procedure and the original input/output examples.
- [Anonymized source-data artifact](Auto_Cross_Data_Anonymous.csv): the data file included with the original project.

The SQL expects `CrossMaster_Raw(PartID, Part_Number, Type)`, while the published data description uses company part, crossing number, and cross-name labels. That mapping is part of the original environment's preparation.

The implementation reference retains the original SQL and selected worked examples. Recreating the company workflow requires its database mapping and data preparation.
