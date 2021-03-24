### ORDER BY

- similar to the syntax of ORDER BY in SQL language
- sort data ASC / DESC
- single reducer

`SELECT * FROM employees_guru ORDER BY Department;`

### GROUP BY

- similar to the syntax of GROUP BY in SQL language

`SELECT Department, count(*) FROM employees_guru GROUP BY Department;`

### SORT BY

- similar to the syntax of GROUP BY in SQL language
- sort the rows before feeding to the reducer

`SELECT * from employees_guru SORT BY Id DESC;`

### CLUSTER BY

- distribute the rows among reducers
- columns will go to the multiple reducers at the back end
- frontend alternative for Sort by and Distribute By

`SELECT  Id, Name from employees_guru CLUSTER BY Id;`

### DISTRIBUTE BY

- distribute the rows among reducers
- All Distribute BY columns will go to the same reducer
- ensures each of N reducers gets non-overlapping ranges of column
- doesn't sort the output of each reducer

`SELECT  Id, Name from employees_guru DISTRIBUTE BY Id;`