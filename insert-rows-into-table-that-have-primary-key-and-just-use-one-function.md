dbms_errlog.create_error_log
log errors reject limit limited


This procedure creates the error logging table needed to use the DML error logging capability.
LONG, CLOB, BLOB, BFILE, and ADT datatypes are not supported in the columns.

Syntax
DBMS_ERRLOG.CREATE_ERROR_LOG(
  dml_table_name       IN  VARCHAR2,
  err_log_table_name   IN  VARCHAR2 := NULL,
  err_log_table_owner  IN  VARCHAR2 := NULL,
  err_log_table_space  IN  VARCHAR2 := NULL,
  skip_unsupported     IN  BOOLEAN := FALSE);


Table 66–2 CREATE_ERROR_LOG Procedure Parameters
Parameter
dml_table_name
err_log_table_name
err_log_table_owner
err_log_table_space
skip_unsupported
Description
The name of the DML table to base the error logging table on. The name can be fully qualified (for example, emp, scott.emp, "EMP", "SCOTT"."EMP"). If a name component is enclosed in double quotes, it will not be upper cased.
The name of the error logging table you will create.
The default is the first 25 characters in the name of the DML table
prefixed with 'ERR$_'. Examples are the following: dml_table_name: 'EMP', err_log_table_name: 'ERR$_EMP' dml_table_name: '"Emp2"', err_log_table_name: 'ERR$_Emp2'
The name of the owner of the error logging table. You can specify the owner in dml_table_name. Otherwise, the schema of the current connected user is used.
The tablespace the error logging table will be created in. If not specified, the default tablespace for the user owning the DML error logging table will be used.
When set to TRUE, column types that are not supported by error logging will be skipped over and not added to the error logging table.
When set to FALSE, an unsupported column type will cause the procedure to terminate.
The default is FALSE.
Summary of DBMS_ERRLOG Subprograms
  