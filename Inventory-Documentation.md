# Welcome to the GIS-Inventory wiki
This wiki page documents the sql queries used to manage MTCs Spatial Database Inventory.  

**Primary Contacts**:

**Kearey Smith**

GIS Manager

Extension x5738

Email: ksmith@mtc.ca.gov


**Solana Foo**

Database Administrator

Extension x5608

Email: sfoo@mtc.ca.gov

----

## Metadata Review Queries
Select Metadata from Inventory

`SELECT        `
`gdb.UUID,`
`vw.[Schema],`
`vw.[Schema] + '.' + vw.[Table] AS SchemaTable, `
`--'GISDB1.' + gdb.Name AS DataSetName, `
`gdb.Name, `
`gdb.Documentation.value('(*/dataIdInfo/idCitation/resTitle)[1]', 'nvarchar(max)') AS Title,`
`REVERSE(STUFF(REVERSE(REPLACE(REPLACE(CAST(Inventory.GetTags(gdb.Documentation) AS nvarchar(MAX)), '</keyword>', ','), '<keyword>', '')), 1, 1, '')) AS Tags,`
`gdb.Documentation.value('(*/dataIdInfo/idPurp)[1]', 'nvarchar(max)') AS Purpose, gdb.Documentation.value('(*/dataIdInfo/idAbs)[1]', 'nvarchar(max)') AS Abstract, `
`ISNULL(gdb.Documentation.value('(*/dataIdInfo/idPurp)[1]', 'nvarchar(max)'), N'') + ' ' + ISNULL(gdb.Documentation.value('(*/dataIdInfo/idAbs)[1]', 'nvarchar(max)'), N'') AS Description, `
`vw.RowCnt, gdb.Documentation.value('(*/dataIdInfo/idCredit)[1]', 'nvarchar(max)') AS Credit, `
`CASE WHEN gdb.Documentation.value('(*/dataIdInfo/resConst/Consts/useLimit)[1]', 'nvarchar(max)') IS NOT NULL THEN gdb.Documentation.value('(*/dataIdInfo/resConst/Consts/useLimit)[1]', 'nvarchar(max)') ELSE 'NONE' END AS UseLimitations,`
`CASE WHEN gdb.Documentation.value('(*/Esri/ModDate)[1]', 'nvarchar(max)') IS NOT NULL THEN Convert(VARCHAR, gdb.Documentation.value('(*/Esri/ModDate)[1]', 'datetime'), 101) ELSE 'NONE' END AS MetaModifiedDate,`
`gdb.Documentation.value('(*/mdContact/rpIndName)[1]', 'nvarchar(max)') AS M_Contact_Name, `
`gdb.Documentation.value('(*/mdContact/rpOrgName)[1]', 'nvarchar(max)') AS M_Contact_Organization, `
`gdb.Documentation.value('(*/mdContact/rpPosName)[1]', 'nvarchar(max)') AS M_Contact_Position, `
`gdb.Documentation.value('(*/mdContact/rpCntInfo/cntAddress)[1]', 'nvarchar(max)') AS M_Contact_Email, `
`gdb.Documentation.value('(*/refSysInfo/RefSystem/refSysID/identCode/@code)[1]', 'int') AS EPSG, `
`gdb.Documentation.value('(*/Binary/Thumbnail/Data)[1]', 'nvarchar(max)') AS Thumbnail `
`FROM Inventory.TblRowCnt AS vw LEFT OUTER JOIN sde.GDB_ITEMS AS gdb ON vw.Name = gdb.Name`
`WHERE (gdb.Name IS NOT NULL) AND (vw.[Schema] IN ('ADMINISTRATIVE', 'DEMOGRAPHIC', 'ENVIRONMENTAL', 'POLICY', 'ABAG', 'TRANSPORTATION', 'MODELING'))`
`Order By vw.[Schema], MetaModifiedDate ASC`


