1. If source data field has a default value set, it will not transfer if set to 'null'.  Workaround - use set value in the field mapper.

2. If source and target databases have duplicate GlobalIDs (as a result of preserving GlobalIDs) may result in an error from the DBMS.  

          Example from SQL Server: ERROR 000224: Cannot insert features - Underlying DBMS error [[Microsoft][ODBC Driver 13 for SQL Server][SQL Server]Cannot insert duplicate key row in object 'UNAdmin.SERVICEAREA' with unique index 'UUID_42'. The duplicate key value is (a664a9dc-6550-4778-a0c2-eb98c74d4c60).]