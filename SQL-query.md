Once a user have created the [[Tables]], they can query the table using SQL via the `SQL` function.
The output of this function has the **Table** value type.

### Syntax

    SQL(query, [param1], ...)

The query and the params must be **String** values.
(We hope to support Number and other types of parameters in future releases.)
The query must be a single SQL SELECT statement, possibly containing `?`.
When `?` exists in the query, the query is treated like a SQL prepared statement,
where each `?` is substituted by the values param1, ... in order.
The number of parameters must match the number of `?` in the query.
Each parameter must evaluate to a single value; that is, it cannot refer to a range.

There can be at most 29 parameters.

### Example
Assume that the following table named *EmployeeList* has been created.

| Employee |  Dept  |
| -------- | ------ |
|  Jesse   |   IT   |
|  Mike    |  Sales |
|  Rhonda  |  Engr  |
|  Lee     |  Engr  |
|  Lanisha |  Engr  |

After entering the formula `=SQL("SELECT * FROM EmployeeList WHERE Dept = 'Engr'")` into cell A1, it will display the value [3x2].
The displayed value indicates that the cell contains a **Table** value, within which there are
3 rows and 2 columns/attributes. In order to view the entries inside the table value, one must
use the function `INDEX`, as in the example below.

|       |    A    |    B    |
| ----- | ------- | ------- |
| **1** | `=SQL("SELECT * FROM EmployeeList WHERE Dept = 'Engr'")` [3x2] |    |
| **2** | `=INDEX(A1,1,1)` Rhonda   | `=INDEX(A1,1,2)` Engr |
| **3** | `=INDEX(A1,2,1)` Lee      | `=INDEX(A1,2,2)` Engr |
| **4** | `=INDEX(A1,3,1)` Lanisha  | `=INDEX(A1,3,2)` Engr |

One can also call `SQL` on the result of these operations directly.

|       |    A    |
| ----- | ------- |
| **5** | `=INDEX(SQL("SELECT * FROM EmployeeList WHERE Dept = 'Engr'"),2,1)` Lee |

It is also possible to use String values stored in other cells.

|       |    A    | B |
| ----- | ------- | - |
| **6** | SELECT * FROM EmployeeList WHERE Dept = ? | Engr | 
| **7** | `=SQL(A6, B6)` [3x2] | |