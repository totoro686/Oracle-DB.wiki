Truncate - Data truncated by using truncate statement is lost permanently and cannot be retrieved even by rollback. Truncate command does not use rollback segment during its execution, hence it is fast.

Delete - Data deleted by using the delete statement can be retrieved back by rollback. Delete statement does not free up the table object allocated space.
