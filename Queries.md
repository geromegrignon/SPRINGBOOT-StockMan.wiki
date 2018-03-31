##### Select all elements from a table
`SELECT * FROM supply;`

##### Select an element from a table
`SELECT * FROM supply where supply_id = ?;`

##### Select all orders of a supply
`Select name, quantity, delivery_date FROM supply, order where name = ?;`

##### Create a new element into a table
`INSERT INTO supply (ID, NAME, DESCRIPTION) VALUES (?,?,?)`

##### Update an element from a table
`UPDATE supply SET name = ?, description = ? WHERE supply_id = ?`

##### Delete an element from a table
`DELETE FROM supply WHERE supply_id = ?`