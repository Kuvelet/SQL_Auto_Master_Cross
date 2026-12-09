# Parts Cross-Reference System: Implementation Reference

This reference preserves the original stored procedure and selected fields from the original anonymized worked example. See the [project README](../README.md) for the business context and current scope.

## Transformation

### Input structure

The source description uses `CompanyPart#`, `Crossing_Number`, and `CrossName`. The procedure reads the corresponding fields as `PartID`, `Part_Number`, and `Type` from `dbo.CrossMaster_Raw`.

These original example rows show several external numbers associated with one company part:

| CompanyPart#     | Crossing_Number | CrossName      |
|---------|-------------|-----------|
| PartID_1 | DRL451     | ACDelco   |
| PartID_1 | ZEF1066    | Beru      |
| PartID_1 | ZEF1076    | Beru      |
| PartID_1 | ZEF787     | Beru      |
| PartID_1 | 4158       | Bougicord |
| PartID_1 | 600/217    | Bremi     |
| PartID_1 | LS99/190   | Champion  |
| PartID_1 | 7683       | Doduco    |
| PartID_1 | 4.8616     | Facet     |
| PartID_1 | BK931530   | IISI      |
| PartID_1 | FP-1265    | Ilkerler  |
| PartID_1 | CCO.74240  | Mecra     |
| PartID_1 | 300890787  | OEMCond   |
| PartID_1 | 77776810   | OEMCond   |
| PartID_1 | 7776810    | OEMCond   |
| PartID_1 | 776810     | OEMCond   |
| PartID_1 | 1810       | Unuvar    |

### Output structure

The procedure creates `dbo.CrossMaster_PartID` with one column per configured reference type. Full outer joins retain partially populated brand coverage and generate combinations when several references exist for the same company part.

This is a projection of the original illustrative output. Additional reference columns and rows are omitted here.

| PartID | OEMCond | BERU | ACDelco |
| --- | --- | --- | --- |
| PartID_1 | 300890787 | ZEF787 | DRL451 |
| PartID_1 | 77776810 | ZEF787 | DRL451 |
| PartID_1 | 7776810 | ZEF787 | DRL451 |
| PartID_1 | 776810 | ZEF787 | DRL451 |
| PartID_1 | 300890787 | ZEF1066 | DRL451 |

These rows illustrate the documented transformation shape; they are not results from a new database execution. Cross-references come from the source relationships, and their presence in the same row does not independently prove engineering interchangeability.

### Original stored procedure

The SQL below is preserved verbatim from the original README. It uses the original database and table names, explicitly configures the reference types, and drops and recreates its output table.

```sql
USE [MASTER]
GO
/****** Object:  StoredProcedure [dbo].[usp_CreateCrossMaster]    Script Date: 3/17/2025 4:08:27 PM ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
ALTER PROCEDURE [dbo].[usp_CreateCrossMaster]
AS
BEGIN
    -- Drop the table if it already exists
    IF OBJECT_ID('dbo.CrossMaster_PartID', 'U') IS NOT NULL
    BEGIN
        DROP TABLE dbo.CrossMaster_PartID;
    END;

    -- Define CTEs for each 'Type'
    WITH BERU_CTE AS (
        SELECT PartID, Part_Number
        FROM [dbo].[CrossMaster_Raw]
        WHERE Type = 'BERU'
    ),
    Bougicord_CTE AS (
        SELECT PartID, Part_Number
        FROM [dbo].[CrossMaster_Raw]
        WHERE Type = 'Bougicord'
    ),
    Bremi_CTE AS (
        SELECT PartID, Part_Number
        FROM [dbo].[CrossMaster_Raw]
        WHERE Type = 'Bremi'
    ),
    Mecra_CTE AS (
        SELECT PartID, Part_Number
        FROM [dbo].[CrossMaster_Raw]
        WHERE Type = 'Mecra'
    ),
    ValuCraft_CTE AS (
        SELECT PartID, Part_Number
        FROM [dbo].[CrossMaster_Raw]
        WHERE Type = 'ValuCraft'
    ),
    ACDelco_CTE AS (
        SELECT PartID, Part_Number
        FROM [dbo].[CrossMaster_Raw]
        WHERE Type = 'ACDelco'
    ),
    B_B_Long_CTE AS (
        SELECT PartID, Part_Number
        FROM [dbo].[CrossMaster_Raw]
        WHERE Type = 'B&B_Long'
    ),
    B_B_CTE AS (
        SELECT PartID, Part_Number
        FROM [dbo].[CrossMaster_Raw]
        WHERE Type = 'B&B'
    ),
    BoschCond_CTE AS (
        SELECT PartID, Part_Number
        FROM [dbo].[CrossMaster_Raw]
        WHERE Type = 'BoschCond'
    ),
    Brecav_CTE AS (
        SELECT PartID, Part_Number
        FROM [dbo].[CrossMaster_Raw]
        WHERE Type = 'Brecav'
    ),
    Carol_CTE AS (
        SELECT PartID, Part_Number
        FROM [dbo].[CrossMaster_Raw]
        WHERE Type = 'Carol'
    ),
    Champion_CTE AS (
        SELECT PartID, Part_Number
        FROM [dbo].[CrossMaster_Raw]
        WHERE Type = 'Champion'
    ),
    Delphi_CTE AS (
        SELECT PartID, Part_Number
        FROM [dbo].[CrossMaster_Raw]
        WHERE Type = 'Delphi'
    ),
    Doduco_CTE AS (
        SELECT PartID, Part_Number
        FROM [dbo].[CrossMaster_Raw]
        WHERE Type = 'Doduco'
    ),
    Facet_CTE AS (
        SELECT PartID, Part_Number
        FROM [dbo].[CrossMaster_Raw]
        WHERE Type = 'Facet'
    ),
    IISI_CTE AS (
        SELECT PartID, Part_Number
        FROM [dbo].[CrossMaster_Raw]
        WHERE Type = 'IISI'
    ),
    Ilkerler_CTE AS (
        SELECT PartID, Part_Number
        FROM [dbo].[CrossMaster_Raw]
        WHERE Type = 'Ilkerler'
    ),
    Intermotor_CTE AS (
        SELECT PartID, Part_Number
        FROM [dbo].[CrossMaster_Raw]
        WHERE Type = 'Intermotor'
    ),
    Janmor_CTE AS (
        SELECT PartID, Part_Number
        FROM [dbo].[CrossMaster_Raw]
        WHERE Type = 'Janmor'
    ),
    Magneti_CTE AS (
        SELECT PartID, Part_Number
        FROM [dbo].[CrossMaster_Raw]
        WHERE Type = 'Magneti'
    ),
    Moroso_CTE AS (
        SELECT PartID, Part_Number
        FROM [dbo].[CrossMaster_Raw]
        WHERE Type = 'Moroso'
    ),
    NGK_CTE AS (
        SELECT PartID, Part_Number
        FROM [dbo].[CrossMaster_Raw]
        WHERE Type = 'NGK'
    ),
    ProSpark_CTE AS (
        SELECT PartID, Part_Number
        FROM [dbo].[CrossMaster_Raw]
        WHERE Type = 'ProSpark'
    ),
    Sentech_CTE AS (
        SELECT PartID, Part_Number
        FROM [dbo].[CrossMaster_Raw]
        WHERE Type = 'Sentech'
    ),
    SMP_CTE AS (
        SELECT PartID, Part_Number
        FROM [dbo].[CrossMaster_Raw]
        WHERE Type = 'SMP'
    ),
    Tesla_CTE AS (
        SELECT PartID, Part_Number
        FROM [dbo].[CrossMaster_Raw]
        WHERE Type = 'Tesla'
    ),
    Unuvar_CTE AS (
        SELECT PartID, Part_Number
        FROM [dbo].[CrossMaster_Raw]
        WHERE Type = 'Unuvar'
    ),
    OEMCond_CTE AS (
        SELECT PartID, Part_Number
        FROM [dbo].[CrossMaster_Raw]
        WHERE Type = 'OEMCond'
    )

    -- Insert the final result into CrossMaster_PartID table
    SELECT
        COALESCE(BERU_CTE.PartID, Bougicord_CTE.PartID, Bremi_CTE.PartID, Mecra_CTE.PartID, ValuCraft_CTE.PartID, ACDelco_CTE.PartID,
                 B_B_Long_CTE.PartID, B_B_CTE.PartID, BoschCond_CTE.PartID, Brecav_CTE.PartID, Carol_CTE.PartID, Champion_CTE.PartID,
                 Delphi_CTE.PartID, Doduco_CTE.PartID, Facet_CTE.PartID, IISI_CTE.PartID, Ilkerler_CTE.PartID, Intermotor_CTE.PartID,
                 Janmor_CTE.PartID, Magneti_CTE.PartID, Moroso_CTE.PartID, NGK_CTE.PartID, ProSpark_CTE.PartID, Sentech_CTE.PartID,
                 SMP_CTE.PartID, Tesla_CTE.PartID, Unuvar_CTE.PartID, OEMCond_CTE.PartID) AS PartID,
        BERU_CTE.Part_Number AS BERU,
        Bougicord_CTE.Part_Number AS Bougicord,
        Bremi_CTE.Part_Number AS Bremi,
        Mecra_CTE.Part_Number AS Mecra,
        ValuCraft_CTE.Part_Number AS ValuCraft,
        ACDelco_CTE.Part_Number AS ACDelco,
        B_B_Long_CTE.Part_Number AS B_B_Long,
        B_B_CTE.Part_Number AS B_B,
        BoschCond_CTE.Part_Number AS BoschCond,
        Brecav_CTE.Part_Number AS Brecav,
        Carol_CTE.Part_Number AS Carol,
        Champion_CTE.Part_Number AS Champion,
        Delphi_CTE.Part_Number AS Delphi,
        Doduco_CTE.Part_Number AS Doduco,
        Facet_CTE.Part_Number AS Facet,
        IISI_CTE.Part_Number AS IISI,
        Ilkerler_CTE.Part_Number AS Ilkerler,
        Intermotor_CTE.Part_Number AS Intermotor,
        Janmor_CTE.Part_Number AS Janmor,
        Magneti_CTE.Part_Number AS Magneti,
        Moroso_CTE.Part_Number AS Moroso,
        NGK_CTE.Part_Number AS NGK,
        ProSpark_CTE.Part_Number AS ProSpark,
        Sentech_CTE.Part_Number AS Sentech,
        SMP_CTE.Part_Number AS SMP,
        Tesla_CTE.Part_Number AS Tesla,
        Unuvar_CTE.Part_Number AS Unuvar,
        OEMCond_CTE.Part_Number AS OEMCond
    INTO dbo.CrossMaster_PartID
    FROM
        BERU_CTE
    FULL OUTER JOIN Bougicord_CTE ON BERU_CTE.PartID = Bougicord_CTE.PartID
    FULL OUTER JOIN Bremi_CTE ON COALESCE(BERU_CTE.PartID, Bougicord_CTE.PartID) = Bremi_CTE.PartID
    FULL OUTER JOIN Mecra_CTE ON COALESCE(BERU_CTE.PartID, Bougicord_CTE.PartID, Bremi_CTE.PartID) = Mecra_CTE.PartID
    FULL OUTER JOIN ValuCraft_CTE ON COALESCE(BERU_CTE.PartID, Bougicord_CTE.PartID, Bremi_CTE.PartID, Mecra_CTE.PartID) = ValuCraft_CTE.PartID
    FULL OUTER JOIN ACDelco_CTE ON COALESCE(BERU_CTE.PartID, Bougicord_CTE.PartID, Bremi_CTE.PartID, Mecra_CTE.PartID, ValuCraft_CTE.PartID) = ACDelco_CTE.PartID
    FULL OUTER JOIN B_B_Long_CTE ON COALESCE(BERU_CTE.PartID, Bougicord_CTE.PartID, Bremi_CTE.PartID, Mecra_CTE.PartID, ValuCraft_CTE.PartID, ACDelco_CTE.PartID) = B_B_Long_CTE.PartID
    FULL OUTER JOIN B_B_CTE ON COALESCE(BERU_CTE.PartID, Bougicord_CTE.PartID, Bremi_CTE.PartID, Mecra_CTE.PartID, ValuCraft_CTE.PartID, ACDelco_CTE.PartID, B_B_Long_CTE.PartID) = B_B_CTE.PartID
    FULL OUTER JOIN BoschCond_CTE ON COALESCE(BERU_CTE.PartID, Bougicord_CTE.PartID, Bremi_CTE.PartID, Mecra_CTE.PartID, ValuCraft_CTE.PartID, ACDelco_CTE.PartID, B_B_Long_CTE.PartID, B_B_CTE.PartID) = BoschCond_CTE.PartID
    FULL OUTER JOIN Brecav_CTE ON COALESCE(BERU_CTE.PartID, Bougicord_CTE.PartID, Bremi_CTE.PartID, Mecra_CTE.PartID, ValuCraft_CTE.PartID, ACDelco_CTE.PartID, B_B_Long_CTE.PartID, B_B_CTE.PartID, BoschCond_CTE.PartID) = Brecav_CTE.PartID
    FULL OUTER JOIN Carol_CTE ON COALESCE(BERU_CTE.PartID, Bougicord_CTE.PartID, Bremi_CTE.PartID, Mecra_CTE.PartID, ValuCraft_CTE.PartID, ACDelco_CTE.PartID, B_B_Long_CTE.PartID, B_B_CTE.PartID, BoschCond_CTE.PartID, Brecav_CTE.PartID) = Carol_CTE.PartID
    FULL OUTER JOIN Champion_CTE ON COALESCE(BERU_CTE.PartID, Bougicord_CTE.PartID, Bremi_CTE.PartID, Mecra_CTE.PartID, ValuCraft_CTE.PartID, ACDelco_CTE.PartID, B_B_Long_CTE.PartID, B_B_CTE.PartID, BoschCond_CTE.PartID, Brecav_CTE.PartID, Carol_CTE.PartID) = Champion_CTE.PartID
    FULL OUTER JOIN Delphi_CTE ON COALESCE(BERU_CTE.PartID, Bougicord_CTE.PartID, Bremi_CTE.PartID, Mecra_CTE.PartID, ValuCraft_CTE.PartID, ACDelco_CTE.PartID, B_B_Long_CTE.PartID, B_B_CTE.PartID, BoschCond_CTE.PartID, Brecav_CTE.PartID, Carol_CTE.PartID, Champion_CTE.PartID) = Delphi_CTE.PartID
    FULL OUTER JOIN Doduco_CTE ON COALESCE(BERU_CTE.PartID, Bougicord_CTE.PartID, Bremi_CTE.PartID, Mecra_CTE.PartID, ValuCraft_CTE.PartID, ACDelco_CTE.PartID, B_B_Long_CTE.PartID, B_B_CTE.PartID, BoschCond_CTE.PartID, Brecav_CTE.PartID, Carol_CTE.PartID, Champion_CTE.PartID, Delphi_CTE.PartID) = Doduco_CTE.PartID
    FULL OUTER JOIN Facet_CTE ON COALESCE(BERU_CTE.PartID, Bougicord_CTE.PartID, Bremi_CTE.PartID, Mecra_CTE.PartID, ValuCraft_CTE.PartID, ACDelco_CTE.PartID, B_B_Long_CTE.PartID, B_B_CTE.PartID, BoschCond_CTE.PartID, Brecav_CTE.PartID, Carol_CTE.PartID, Champion_CTE.PartID, Delphi_CTE.PartID, Doduco_CTE.PartID) = Facet_CTE.PartID
    FULL OUTER JOIN IISI_CTE ON COALESCE(BERU_CTE.PartID, Bougicord_CTE.PartID, Bremi_CTE.PartID, Mecra_CTE.PartID, ValuCraft_CTE.PartID, ACDelco_CTE.PartID, B_B_Long_CTE.PartID, B_B_CTE.PartID, BoschCond_CTE.PartID, Brecav_CTE.PartID, Carol_CTE.PartID, Champion_CTE.PartID, Delphi_CTE.PartID, Doduco_CTE.PartID, Facet_CTE.PartID) = IISI_CTE.PartID
    FULL OUTER JOIN Ilkerler_CTE ON COALESCE(BERU_CTE.PartID, Bougicord_CTE.PartID, Bremi_CTE.PartID, Mecra_CTE.PartID, ValuCraft_CTE.PartID, ACDelco_CTE.PartID, B_B_Long_CTE.PartID, B_B_CTE.PartID, BoschCond_CTE.PartID, Brecav_CTE.PartID, Carol_CTE.PartID, Champion_CTE.PartID, Delphi_CTE.PartID, Doduco_CTE.PartID, Facet_CTE.PartID, IISI_CTE.PartID) = Ilkerler_CTE.PartID
    FULL OUTER JOIN Intermotor_CTE ON COALESCE(BERU_CTE.PartID, Bougicord_CTE.PartID, Bremi_CTE.PartID, Mecra_CTE.PartID, ValuCraft_CTE.PartID, ACDelco_CTE.PartID, B_B_Long_CTE.PartID, B_B_CTE.PartID, BoschCond_CTE.PartID, Brecav_CTE.PartID, Carol_CTE.PartID, Champion_CTE.PartID, Delphi_CTE.PartID, Doduco_CTE.PartID, Facet_CTE.PartID, IISI_CTE.PartID, Ilkerler_CTE.PartID) = Intermotor_CTE.PartID
    FULL OUTER JOIN Janmor_CTE ON COALESCE(BERU_CTE.PartID, Bougicord_CTE.PartID, Bremi_CTE.PartID, Mecra_CTE.PartID, ValuCraft_CTE.PartID, ACDelco_CTE.PartID, B_B_Long_CTE.PartID, B_B_CTE.PartID, BoschCond_CTE.PartID, Brecav_CTE.PartID, Carol_CTE.PartID, Champion_CTE.PartID, Delphi_CTE.PartID, Doduco_CTE.PartID, Facet_CTE.PartID, IISI_CTE.PartID, Ilkerler_CTE.PartID, Intermotor_CTE.PartID) = Janmor_CTE.PartID
    FULL OUTER JOIN Magneti_CTE ON COALESCE(BERU_CTE.PartID, Bougicord_CTE.PartID, Bremi_CTE.PartID, Mecra_CTE.PartID, ValuCraft_CTE.PartID, ACDelco_CTE.PartID, B_B_Long_CTE.PartID, B_B_CTE.PartID, BoschCond_CTE.PartID, Brecav_CTE.PartID, Carol_CTE.PartID, Champion_CTE.PartID, Delphi_CTE.PartID, Doduco_CTE.PartID, Facet_CTE.PartID, IISI_CTE.PartID, Ilkerler_CTE.PartID, Intermotor_CTE.PartID, Janmor_CTE.PartID) = Magneti_CTE.PartID
    FULL OUTER JOIN Moroso_CTE ON COALESCE(BERU_CTE.PartID, Bougicord_CTE.PartID, Bremi_CTE.PartID, Mecra_CTE.PartID, ValuCraft_CTE.PartID, ACDelco_CTE.PartID, B_B_Long_CTE.PartID, B_B_CTE.PartID, BoschCond_CTE.PartID, Brecav_CTE.PartID, Carol_CTE.PartID, Champion_CTE.PartID, Delphi_CTE.PartID, Doduco_CTE.PartID, Facet_CTE.PartID, IISI_CTE.PartID, Ilkerler_CTE.PartID, Intermotor_CTE.PartID, Janmor_CTE.PartID, Magneti_CTE.PartID) = Moroso_CTE.PartID
    FULL OUTER JOIN NGK_CTE ON COALESCE(BERU_CTE.PartID, Bougicord_CTE.PartID, Bremi_CTE.PartID, Mecra_CTE.PartID, ValuCraft_CTE.PartID, ACDelco_CTE.PartID, B_B_Long_CTE.PartID, B_B_CTE.PartID, BoschCond_CTE.PartID, Brecav_CTE.PartID, Carol_CTE.PartID, Champion_CTE.PartID, Delphi_CTE.PartID, Doduco_CTE.PartID, Facet_CTE.PartID, IISI_CTE.PartID, Ilkerler_CTE.PartID, Intermotor_CTE.PartID, Janmor_CTE.PartID, Magneti_CTE.PartID, Moroso_CTE.PartID) = NGK_CTE.PartID
    FULL OUTER JOIN ProSpark_CTE ON COALESCE(BERU_CTE.PartID, Bougicord_CTE.PartID, Bremi_CTE.PartID, Mecra_CTE.PartID, ValuCraft_CTE.PartID, ACDelco_CTE.PartID, B_B_Long_CTE.PartID, B_B_CTE.PartID, BoschCond_CTE.PartID, Brecav_CTE.PartID, Carol_CTE.PartID, Champion_CTE.PartID, Delphi_CTE.PartID, Doduco_CTE.PartID, Facet_CTE.PartID, IISI_CTE.PartID, Ilkerler_CTE.PartID, Intermotor_CTE.PartID, Janmor_CTE.PartID, Magneti_CTE.PartID, Moroso_CTE.PartID, NGK_CTE.PartID) = ProSpark_CTE.PartID
    FULL OUTER JOIN Sentech_CTE ON COALESCE(BERU_CTE.PartID, Bougicord_CTE.PartID, Bremi_CTE.PartID, Mecra_CTE.PartID, ValuCraft_CTE.PartID, ACDelco_CTE.PartID, B_B_Long_CTE.PartID, B_B_CTE.PartID, BoschCond_CTE.PartID, Brecav_CTE.PartID, Carol_CTE.PartID, Champion_CTE.PartID, Delphi_CTE.PartID, Doduco_CTE.PartID, Facet_CTE.PartID, IISI_CTE.PartID, Ilkerler_CTE.PartID, Intermotor_CTE.PartID, Janmor_CTE.PartID, Magneti_CTE.PartID, Moroso_CTE.PartID, NGK_CTE.PartID, ProSpark_CTE.PartID) = Sentech_CTE.PartID
    FULL OUTER JOIN SMP_CTE ON COALESCE(BERU_CTE.PartID, Bougicord_CTE.PartID, Bremi_CTE.PartID, Mecra_CTE.PartID, ValuCraft_CTE.PartID, ACDelco_CTE.PartID, B_B_Long_CTE.PartID, B_B_CTE.PartID, BoschCond_CTE.PartID, Brecav_CTE.PartID, Carol_CTE.PartID, Champion_CTE.PartID, Delphi_CTE.PartID, Doduco_CTE.PartID, Facet_CTE.PartID, IISI_CTE.PartID, Ilkerler_CTE.PartID, Intermotor_CTE.PartID, Janmor_CTE.PartID, Magneti_CTE.PartID, Moroso_CTE.PartID, NGK_CTE.PartID, ProSpark_CTE.PartID, Sentech_CTE.PartID) = SMP_CTE.PartID
    FULL OUTER JOIN Tesla_CTE ON COALESCE(BERU_CTE.PartID, Bougicord_CTE.PartID, Bremi_CTE.PartID, Mecra_CTE.PartID, ValuCraft_CTE.PartID, ACDelco_CTE.PartID, B_B_Long_CTE.PartID, B_B_CTE.PartID, BoschCond_CTE.PartID, Brecav_CTE.PartID, Carol_CTE.PartID, Champion_CTE.PartID, Delphi_CTE.PartID, Doduco_CTE.PartID, Facet_CTE.PartID, IISI_CTE.PartID, Ilkerler_CTE.PartID, Intermotor_CTE.PartID, Janmor_CTE.PartID, Magneti_CTE.PartID, Moroso_CTE.PartID, NGK_CTE.PartID, ProSpark_CTE.PartID, Sentech_CTE.PartID, SMP_CTE.PartID) = Tesla_CTE.PartID
    FULL OUTER JOIN Unuvar_CTE ON COALESCE(BERU_CTE.PartID, Bougicord_CTE.PartID, Bremi_CTE.PartID, Mecra_CTE.PartID, ValuCraft_CTE.PartID, ACDelco_CTE.PartID, B_B_Long_CTE.PartID, B_B_CTE.PartID, BoschCond_CTE.PartID, Brecav_CTE.PartID, Carol_CTE.PartID, Champion_CTE.PartID, Delphi_CTE.PartID, Doduco_CTE.PartID, Facet_CTE.PartID, IISI_CTE.PartID, Ilkerler_CTE.PartID, Intermotor_CTE.PartID, Janmor_CTE.PartID, Magneti_CTE.PartID, Moroso_CTE.PartID, NGK_CTE.PartID, ProSpark_CTE.PartID, Sentech_CTE.PartID, SMP_CTE.PartID, Tesla_CTE.PartID) = Unuvar_CTE.PartID
    FULL OUTER JOIN OEMCond_CTE ON COALESCE(BERU_CTE.PartID, Bougicord_CTE.PartID, Bremi_CTE.PartID, Mecra_CTE.PartID, ValuCraft_CTE.PartID, ACDelco_CTE.PartID, B_B_Long_CTE.PartID, B_B_CTE.PartID, BoschCond_CTE.PartID, Brecav_CTE.PartID, Carol_CTE.PartID, Champion_CTE.PartID, Delphi_CTE.PartID, Doduco_CTE.PartID, Facet_CTE.PartID, IISI_CTE.PartID, Ilkerler_CTE.PartID, Intermotor_CTE.PartID, Janmor_CTE.PartID, Magneti_CTE.PartID, Moroso_CTE.PartID, NGK_CTE.PartID, ProSpark_CTE.PartID, Sentech_CTE.PartID, SMP_CTE.PartID, Tesla_CTE.PartID, Unuvar_CTE.PartID) = OEMCond_CTE.PartID;

END;
```
