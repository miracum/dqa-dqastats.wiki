# Metadata Repository

The metadata repository (MDR) is the core part of the `DQAstats` R-package and therefore receives its own section within this documentation. 

Using this MDR, the DQA-tool can be configured to test the data quality of datasets that are stored in either CSV files or SQL-databases. 

Currently supported input data formats / databases are: 
* CSV files (via R package [`data.table`](https://cran.r-project.org/package=data.table))  
* PostgreSQL (via R package [`RPostgres`](https://cran.r-project.org/package=RPostgres))  
* ORACLE (via R package [`RJDBC`](https://cran.r-project.org/package=RJDBC))

By default, the MDR itself is stored in a CSV file --> meaning: **the CSV file is the MDR**.
Each column of the CSV table is a specific *MDR field* and each row is an entry of one distinct *data element* in one database.

The MDR allows the definition of a set of data elements for multiple databases (with databases being either CSV-files or SQL-based databases). This allows for comparing the data quality of this set of data elements between two databases, regardless of their 'data format'. 

The concepts of how the connection of the DQA-tool to the MDR works in detail are described in our publication ["Linking a Consortium-Wide Data Quality Assessment Tool with the MIRACUM Metadata Repository"](https://www.thieme-connect.com/products/ejournals/html/10.1055/s-0041-1733847#N68292).

## MDR: Overview

The following table gives an overview over the available MDR fields and their purpose:

| MDR Field         | Description                                           |
|-------------------|-------------------------------------------------------|
| designation       | The data element's "speaking" term (short). |
| definition        | A (longer) description of the data element. Line breaks ('\\n') are allowed. |
| variable_type     | The data type of the data element. |
| variable_name     | The DQA tool's internal (machine processable) variable name. Internally, corresponding data elements across different systems are renamed with this variable_name, which should not contain spaces or special characters other than underscores "\_". |
| key               | A unique DQA tool-specific identifier key, which is used to  <br>*  compare data elements across different systems  <br>* load corresponding SQL statements from a JSON file, if the data source is a database (please refer to the section [MDR: SQL statements](#mdr-sql-statements) for further information) |
| source_variable_name | The name of the data element in the *source system* database (e.g. the column names in a CSV table or database table). |
| source_table_name | The name of the table, in which the data element is stored in the *source system* databse (the filename in case of CSV files or the table name in case of databases). |
| source_system_name | The name of the *source system* database from which the data element originates. It has to uniquely identify one specific data system and, in the case of analyzing SQL databases, the value needs to correspond with the filename suffix of the JSON files containing the SQL statements for the data elements of the respective data system (please refer to [MDR: SQL statements](#mdr-sql-statements) for further details).|
| source_system_type | The type of the data system. For supported *system types* please refer to [Use the DQA tool](#using-the-dqa-tools). |
| constraints       | A JSON object, describing the allowed values for the corresponding data element. |
| filter            ||
| data_map          ||
| plausibility_relation | A JSON object, describing plausibility checks for the corresponding data element (please refer to [MDR: plausibility relations](#mdr-plausibility-relations) for further details). |
| dqa_assessment | A binary coded indicator, if the information in this specific row is eligable for data quality assessment (dqa_assessment=1) or not (dqa_assessment=0). |
| restricting_date_var | An optional field to specify another column from *source_table_name* of data type *datetime* in order to filter the data by time constraints. |
| restricting_date_format | |

### MDR: Minimum Set of Required MDR Fields

For a seamless functioning of the DQA tool, the following [MDR fields](#mdr-overview) need at least to be defined for each data element:

* designation
* variable_type
* variable_name
* source_variable_name
* source_variable_type
* source_system_name
* source_system_type
* key
* dqa_assessment
* restricting_date_var
* restricting_date_format

## MDR: Variable Types and Constraints

| variable_type | Description | Constraint  |
|---------------|-------------|-------------|
| integer / float | The possible variable types for continuous variables are 'integer' and 'float'. | range:<br>* min <br>* max |
| enumerated | Discrete variables with *a limited number of categories* (appx. < 20-25) should be referenced as 'enumerated' in order to get frequency counts for the respective categories. <br><br>*A limited number of categories* is not further specified. However, the creation of a 'value_set' for a large number of categories does not seem feasible. Instead, the variable type 'string' should be chosen which allows the testing of constraints by using regular expressions. | value_set |
| string | Discrete variables with a large number of categories or where the testing for a specific value set does not seem feasible can be referenced as the variable type 'string'. | regex |
| datetime | The data type for datetime variables. | N/A (<= today by default) |


## MDR: SQL Statements 

### Introduction

When testing SQL-databases with the DQA-tool, it is necessary for the tool to find the corresponding SQL-statement for each database and data element. The mapping between the information of the MDR regarding a set of data elements and the corresponding set of SQL statements is done via the value of the MDR-field 'source_system_name'.

For each data element to be tested by the DQA-tool, an SQL statement needs to be defined. For each database, the set of SQL statements is then stored as key-value-pairs in one single JSON file inside the `SQL`-folder.

It is important here, that the filename of JSON-file contains the 'source_system_name' according to the pattern `SQL_{...}.JSON`, where `{...}` is the respective 'source_system_name' of the database also used in the `mdr.csv` (to ensure the correct mapping, as described above).

The 'keys' for each data element in the JSON-file must match the respective 'key'-value from the `mdr.csv`.

:bulb: For convenience, you can build your own [python scripts](https://gitlab.miracum.org/miracum/dqa/miracumdqa/-/blob/feat_new_coreds_python/inst/application/_utilities/SQL/create_i2b2.py) to create this 'SQL' JSON-files.

### Formatting of SQL Statements

The SQL statements needed to incorporate the data to the DQA-tool do not follow a special syntax, however, some rules must be followed for a correct functioning:

1) 2 Columns; column naming


```bash
# Example:

# if the 'source_system_name' is i2b2,
# the JSON file containing the SQL-statements need to be named

# `SQL/SQL_i2b2.JSON`

# to be correctly identified by the DQA-tool.
```

Inside this JSON-file, the SQL-statements for each data element are organized in 'key' - 'value' - pairs, where each 'key' is the corresponding value from the 'key'-column of the MDR and the value is the SQL-statement to be executed on the database.

## MDR: Plausibility Relations

If a plausibility check is defined in the MDR and all required data elements are available for the respective data system(s), the plausibility check is automatically evaluated by the DQA tool. 

Plausibility statements can be defined in the MDR using JSON objects.

Currently, two types of plausibility statements can be defined to be used with the DQA tool: *uniqueness plausibility* and *atemporal plausibility* statements.  
An exemplary plausibility statement for each type is provided with the [appendix section of our publication](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8387126/#idm140383474314288title).
