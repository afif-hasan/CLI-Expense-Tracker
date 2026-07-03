### Topics Covered during this project ###
The first file that was completed was storage.py
## Storage.py ##
1. used custom exception classes
2. used type hinting for easy readability in future 
3. parameterized queries --> which separates the query and the user input data from each other and prevents sql injection
4. sqlite3.connect() opens (or creates) a database file and returns a connection. Setting row_factory = sqlite3.Row on that connection makes it easy for accessing columns by name instead of by position.