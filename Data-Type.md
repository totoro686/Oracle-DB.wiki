Using VARCHAR2 reduces space consumption.
For example, last_name VARCHAR2(25)
For example, in a single-byte character set, if you enter 10 characters for the last_name column value in a row, then the column in the row piece stores only 10 characters (10 bytes), not 25.