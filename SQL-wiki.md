# Placeholders in SQL PreparedStatement: Positional vs Named parameters

## ? -> positional placeholders
Question mark parameters are called positional parameters. Positional parameters work in a simple way - if you have two positional parameters, you can specify an array with two elements. Array values will be bound in order as they appear in the array.
   
## :name -> named placeholders
Parameters defined with **:** and a **name** are called named parameters. Named parameters don't have to be bound in order they appear. You can also repeat one named parameter multiple times in the statement, but you can bind it only once to pass the value. Named parameter is more concise and is tightly bound to the identification of bindings, not arbitrarily to the order.

The rule is that you can't mix the two in your prepared statement.
Plain JDBC does not support named parameters, but there are painful workarounds.