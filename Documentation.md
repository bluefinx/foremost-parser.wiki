# db.py

Handles database initialisation and connections for Foremost-Parser.

Functions:
- create_database_url(): Create the database URL for connection.
- create_database(): Creates the database if it does not exist.
- connect_database(): Connects to the database and returns a session object.

### create_database_url

```python
def create_database_url(db_password) -> URL
```

Creates a SQLAlchemy database URL for connecting to the PostgreSQL database.

**Arguments**:

- `db_password` _str_ - The database password.

**Returns**:

- `sqlalchemy.engine.URL` - Configured SQLAlchemy URL object for the database.

### create\_database

```python
def create_database() -> bool
```

Connects to the PostgreSQL database and creates the required tables.

Reads the database password from the password file specified in the
environment variable POSTGRES_PASSWORD_FILE or the default PASSWORD_FILE_PATH.
Attempts to connect repeatedly until the database is ready, then creates all tables.

**Returns**:

- `bool` - True if the database was successfully created and tables were initialised,
  False if the password was not found or the connection failed.

### connect\_database

```python
def connect_database() -> Optional[Session]
```

Establishes a connection to the PostgreSQL database and returns a session.

Reads the database password from the password file specified in the
environment variable POSTGRES_PASSWORD_FILE or the default PASSWORD_FILE_PATH.
If the password is found, attempts to connect to the database and create a session.

**Returns**:

  sqlalchemy.orm.session.Session | None: A SQLAlchemy session object if the connection
  was successful or None if the password was missing or the connection failed.

# main.py

Entry point for Foremost-Parser.

This tool parses Foremost output folders and generates a detailed report.

Features:

- Loads and verifies environment variables
- Creates or connects to the database
- Parses the Foremost audit file
- Parses individual recovered files
- Detects duplicates
- Generates a comprehensive report

### abort

```python
def abort(error: str)
```

Logs errors and exceptions and aborts the program.

**Arguments**:

- `error` _str_ - ID of the Image record in the database (if created).

### cleanup

```python
def cleanup(image_id: int, image_name: str, output_path: Path)
```

Deletes potential database entries and output directory for a failed image parsing.

**Arguments**:

- `image_id` _int_ - ID of the Image record in the database (if created).
- `image_name` _str_ - Name of the image, used to locate the output folder.
- `output_path` _Path_ - Base path where image output folders are stored.

### main

```python
def main()
```

Main entry function for Foremost-Parser.

Loads environment variables, connects to the database, parses the Foremost output (audit and files), checks for duplicates and generates the final report.

# crud/

# models/

# parser/

# report/