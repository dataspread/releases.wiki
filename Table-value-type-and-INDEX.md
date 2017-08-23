In addition to value types like Number, String, etc. available in most spreadsheet systems, Dataspread has a unique value type called **Table**. Functions like `SQL` and `UNION` returns a Table value.

# Index
The `INDEX` function is used in order to view the entries within a Table value.

### Syntax

    INDEX(table, row, [column])

The table must be a **Table** value, while the row/column must be integral **Number** values. The rows and columns within a Table value are 1-indexed.

### Example
See the examples in [[SQL query]] and [[Relational Operators]].