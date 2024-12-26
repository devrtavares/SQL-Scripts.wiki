```sql
create table [abc]( id Int );
Insert Into abc select 1
Select * into #abc from [abc]

DECLARE @showConstaints BIT = 1
DECLARE @objectfilter
TABLE (
  [OBJECT_ID] INT
);
DECLARE @tempPreFix NVARCHAR(128) = 'tempdb..';
Insert Into @objectfilter SELECT OBJECT_ID(@tempPrefix+'#abc');
DECLARE @typesForFormatValues 
TABLE (
  [ID] INT,
  [CHECK_MAX_VALUE] INT
);
INSERT  INTO @typesForFormatValues
          Select 59     , 0
    UNION SELECT 62     , 0
    UNION SELECT 98     , 1
    UNION SELECT 99     , 0
    UNION SELECT 106    , 0
    UNION SELECT 108    , 0
    UNION SELECT 165    , 1
    UNION SELECT 167    , 1
    UNION SELECT 173    , 1
    UNION SELECT 175    , 1
    UNION SELECT 231    , 1
    UNION SELECT 239    , 1;
DECLARE @sqlObject
TABLE (
  TABLE_SCHEMA VARCHAR(128)
  , TABLE_NAME VARCHAR(128)
  , TABLE_ID INT
  , COLUMN_ID INT
  , COLUMN_NAME VARCHAR(128)
  , COLUMN_TYPE_NAME VARCHAR(128)
  , COLUMN_TYPE_SIZE VARCHAR(128)
  , COLUMN_NULABLE VARCHAR(128)
);
INSERT INTO @sqlObject
SELECT
      SCHEMA_NAME([T].schema_id) as [TABLE_SCHEMA]
    , [T].name as [TABLE_NAME]
    , [T].OBJECT_ID
    , [C].column_id as COLUMN_ID
    , [C].name as [COLUMN_NAME]
    ,'['+[cType].NAME+']' AS [COLUMN_TYPE_NAME]
    , CASE 
    WHEN [cType].system_type_id IN (SELECT ID FROM @typesForFormatValues) THEN
        '('
        +
        CASE 
        WHEN [C].precision > 0 THEN 
            CAST([C].PRECISION AS VARCHAR)
            + 
            CASE 
            WHEN [C].scale > 0 THEN
            +
            ', '
            +
            CAST([C].scale AS VARCHAR)
            ELSE '' 
            END
        ELSE
        CASE
        WHEN [C].max_length > 0 THEN
            CASE
            WHEN [C].system_type_id IN (SELECT ID FROM @typesForFormatValues WHERE CHECK_MAX_VALUE = 1) THEN 
                CAST(
                  CASE
                  WHEN [C].max_length >= 8000 THEN
                    'max'
                  ELSE 
                    CONVERT(NVARCHAR(11),[C].max_length)
                  END
                AS VARCHAR)
            ELSE
                CAST([C].max_length as VARCHAR)
            END
        ELSE
            ''
        END
    END 
   +
   ')'
   ELSE 
    ''
   END AS [COLUMN_TYPE]
   , CASE WHEN [C].is_nullable = 1 THEN 'NULL' ELSE ' NOT NULL' END AS [COLUMN_NULABLE]
FROM
    SYS.TABLES [T]
    INNER JOIN SYS.COLUMNS [C] ON [C].OBJECT_ID = [T].OBJECT_ID
    INNER JOIN SYS.TYPES [CTYPE] ON [CTYPE].SYSTEM_TYPE_ID = [C].SYSTEM_TYPE_ID
WHERE 
    (SELECT 1 FROM @objectfilter) IS NULL OR [T].OBJECT_ID IN (SELECT [OBJECT_ID] FROM @objectfilter);
INSERT INTO @sqlObject
SELECT
      SCHEMA_NAME([T].schema_id) as [TABLE_SCHEMA]
    , [T].name as [TABLE_NAME]
    , [T].OBJECT_ID
    , [C].column_id as COLUMN_ID
    , [C].name as [COLUMN_NAME]
    ,'['+[cType].NAME+']' AS [COLUMN_TYPE_NAME]
    , CASE 
    WHEN [cType].system_type_id IN (SELECT ID FROM @typesForFormatValues) THEN
        '('
        +
        CASE 
        WHEN [C].precision > 0 THEN 
            CAST([C].PRECISION AS VARCHAR)
            + 
            CASE 
            WHEN [C].scale > 0 THEN
            +
            ', '
            +
            CAST([C].scale AS VARCHAR)
            ELSE '' 
            END
        ELSE
        CASE
        WHEN [C].max_length > 0 THEN
            CASE
            WHEN [C].system_type_id IN (SELECT ID FROM @typesForFormatValues WHERE CHECK_MAX_VALUE = 1) THEN 
                CAST(
                  CASE
                  WHEN [C].max_length >= 8000 THEN
                    'max'
                  ELSE 
                    CONVERT(NVARCHAR(11),[C].max_length)
                  END
                AS VARCHAR)
            ELSE
                CAST([C].max_length as VARCHAR)
            END
        ELSE
            ''
        END
    END 
   +
   ')'
   ELSE 
    ''
   END AS [COLUMN_TYPE]
   , CASE WHEN [C].is_nullable = 1 THEN 'NULL' ELSE ' NOT NULL' END AS [COLUMN_NULABLE]
FROM
    tempdb.SYS.TABLES [T]
    INNER JOIN tempdb.SYS.COLUMNS [C] ON [C].OBJECT_ID = [T].OBJECT_ID
    INNER JOIN tempdb.SYS.TYPES [CTYPE] ON [CTYPE].SYSTEM_TYPE_ID = [C].SYSTEM_TYPE_ID
WHERE 
    (SELECT 1 FROM @objectfilter) IS NULL OR [T].OBJECT_ID IN (SELECT [OBJECT_ID] FROM @objectfilter);
IF @showConstaints = 1
BEGIN
  DECLARE @ConstraintsProspect 
  TABLE (
      [CONSTRAINT_ID] INT,
      [CONSTRAINT_SCHEMA] NVARCHAR(128),
      [CONSTRAINT_NAME] NVARCHAR(128),
      [CONSTRAINT_TYPE] NVARCHAR(128),
      [OBJECT_ID] INT,
      [TABLE_SCHEMA] NVARCHAR(128),
      [TABLE_NAME] NVARCHAR(128),
      [COLUMN_NAME] NVARCHAR(128),
      [REF_OBJECT_ID] INT,
      [REF_TABLE_SCHEMA] NVARCHAR(128),
      [REF_TABLE_NAME] NVARCHAR(128),
      [REF_COLUMN_NAME] NVARCHAR(128)
  );
  INSERT INTO @ConstraintsProspect
    SELECT
        OBJECT_ID(US.CONSTRAINT_SCHEMA+'.'+US.CONSTRAINT_NAME)
      , US.CONSTRAINT_SCHEMA
      , US.CONSTRAINT_NAME
      , CASE WHEN CONSTDETAIL.TYPE = 'F' THEN 'Foreign key' WHEN CONSTDETAIL.TYPE = 'PK' THEN 'Primary Key' WHEN CONSTDETAIL.TYPE = 'UQ' THEN 'Unique Key' END
      , OBJECT_ID(US.TABLE_SCHEMA+'.'+US.TABLE_NAME)
      , US.TABLE_SCHEMA
      , US.TABLE_NAME
      , US.COLUMN_NAME
      , OBJECT_ID(REFS.TABLE_SCHEMA+'.'+REFS.TABLE_NAME)
      , REFS.TABLE_SCHEMA
      , REFS.TABLE_NAME
      , REFS.COLUMN_NAME
    FROM 
    INFORMATION_SCHEMA.CONSTRAINT_COLUMN_USAGE US
      INNER JOIN SYS.OBJECTS CONSTDETAIL ON CONSTDETAIL.OBJECT_ID = OBJECT_ID(US.CONSTRAINT_SCHEMA+'.'+US.CONSTRAINT_NAME)
      LEFT JOIN INFORMATION_SCHEMA.REFERENTIAL_CONSTRAINTS RC ON US.CONSTRAINT_NAME = RC.CONSTRAINT_NAME
      LEFT JOIN INFORMATION_SCHEMA.KEY_COLUMN_USAGE REFS ON REFS.CONSTRAINT_NAME = RC.UNIQUE_CONSTRAINT_NAME
  WHERE 
      (SELECT 1 FROM @objectfilter) IS NULL OR OBJECT_ID(US.TABLE_SCHEMA+'.'+US.TABLE_NAME) IN (SELECT [OBJECT_ID] FROM @objectfilter);
  INSERT INTO @ConstraintsProspect
    SELECT
        OBJECT_ID(US.CONSTRAINT_SCHEMA+'.'+US.CONSTRAINT_NAME)
      , US.CONSTRAINT_SCHEMA
      , US.CONSTRAINT_NAME
      , CASE WHEN CONSTDETAIL.TYPE = 'F' THEN 'Foreign key' WHEN CONSTDETAIL.TYPE = 'PK' THEN 'Primary Key' WHEN CONSTDETAIL.TYPE = 'UQ' THEN 'Unique Key' END
      , OBJECT_ID(US.TABLE_SCHEMA+'.'+US.TABLE_NAME)
      , US.TABLE_SCHEMA
      , US.TABLE_NAME
      , US.COLUMN_NAME
      , OBJECT_ID(REFS.TABLE_SCHEMA+'.'+REFS.TABLE_NAME)
      , REFS.TABLE_SCHEMA
      , REFS.TABLE_NAME
      , REFS.COLUMN_NAME
    FROM 
    tempdb.INFORMATION_SCHEMA.CONSTRAINT_COLUMN_USAGE US
      INNER JOIN tempdb.SYS.OBJECTS CONSTDETAIL ON CONSTDETAIL.OBJECT_ID = OBJECT_ID(US.CONSTRAINT_SCHEMA+'.'+US.CONSTRAINT_NAME)
      LEFT JOIN tempdb.INFORMATION_SCHEMA.REFERENTIAL_CONSTRAINTS RC ON US.CONSTRAINT_NAME = RC.CONSTRAINT_NAME
      LEFT JOIN tempdb.INFORMATION_SCHEMA.KEY_COLUMN_USAGE REFS ON REFS.CONSTRAINT_NAME = RC.UNIQUE_CONSTRAINT_NAME
  WHERE 
      (SELECT 1 FROM @objectfilter) IS NULL OR OBJECT_ID(US.TABLE_SCHEMA+'.'+US.TABLE_NAME) IN (SELECT [OBJECT_ID] FROM @objectfilter);
  DECLARE @RESULT
  TABLE (
    TABLE_SCHEMA VARCHAR(128)
    , TABLE_NAME VARCHAR(128)
    , TABLE_ID INT
    , COLUMN_ID INT
    , COLUMN_NAME VARCHAR(128)
    , COLUMN_TYPE_NAME VARCHAR(128)
    , COLUMN_TYPE_SIZE VARCHAR(128)
    , COLUMN_NULABLE VARCHAR(128)
    , [PK] VARCHAR(128)
    , [PK_REF_TBL_SCHEMA] VARCHAR(128)
    , [PK_REF_TBL_NAME] VARCHAR(128)
    , [PK_REF_TBL_COLUMN] VARCHAR(128)
    , [FK] VARCHAR(128)
    , [FK_REF_TBL_SCHEMA] VARCHAR(128)
    , [FK_REF_TBL_NAME] VARCHAR(128)
    , [FK_REF_TBL_COLUMN] VARCHAR(128)
    , [UQ] VARCHAR(128)
    , [UQ_REF_TBL_SCHEMA] VARCHAR(128)
    , [UQ_REF_TBL_NAME] VARCHAR(128)
    , [UQ_REF_TBL_COLUMN] VARCHAR(128)
  )
  INSERT INTO @RESULT
    SELECT
      T.*
      , [PKS].constraint_name
      , [PKS].ref_table_schema
      , [PKS].ref_table_name
      , [PKS].column_name
      , [FKS].constraint_name
      , [FKS].ref_table_schema
      , [FKS].ref_table_name
      , [FKS].column_name
      , [UQS].constraint_name
      , [UQS].ref_table_schema
      , [UQS].ref_table_name
      , [UQS].column_name
      FROM 
    @sqlObject T
    LEFT JOIN @ConstraintsProspect [FKS] ON [FKS].CONSTRAINT_TYPE = 'Foreign key' AND [FKS].OBJECT_ID = [T].TABLE_ID AND [FKS].COLUMN_NAME = [T].COLUMN_NAME
    LEFT JOIN @ConstraintsProspect [PKS] ON [PKS].CONSTRAINT_TYPE = 'Primary Key' AND [PKS].OBJECT_ID = [T].TABLE_ID AND [PKS].COLUMN_NAME = [T].COLUMN_NAME
    LEFT JOIN @ConstraintsProspect [UQS] ON [UQS].CONSTRAINT_TYPE = 'Unique Key' AND [UQS].OBJECT_ID = [T].TABLE_ID AND [UQS].COLUMN_NAME = [T].COLUMN_NAME
  SELECT * FROM @RESULT
END
ELSE 
BEGIN
 SELECT * FROM @sqlObject
END
```