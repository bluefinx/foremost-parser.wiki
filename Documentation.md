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

## duplicate.py

## file.py

Defines the ORM model for storing individual files extracted by Foremost.

Each file is associated with a forensic image and contains metadata such as size,
hash, timestamps, MIME type and additional JSON metadata. Validation
ensures that string fields do not exceed their maximum length.

### File

```python
class File(Base)
```

Represents a single carved file in the database.

This class stores all metadata related to a file extracted by Foremost,
including hash, size, offsets, MIME type and optional Foremost comments.
It also links the file to its parent Image and to any duplicate groups
it belongs to.

**Attributes**:

- `id` _int_ - Primary key.
- `image_id` _int_ - Foreign key linking to the parent Image.
- `file_name` _str_ - Name of the file.
- `file_type` _str | None_ - Type of the file.
- `file_extension` _str | None_ - File extension.
- `file_extension_mismatch` _bool | None_ - Whether the file extension found by Foremost
  and that by Exiftool are the same.
- `file_mime` _str | None_ - MIME type.
- `file_size` _int | None_ - Size of the file in bytes.
- `file_offset` _int | None_ - Offset within the source image.
- `file_path` _str | None_ - File path in output directory.
- `file_hash` _str | None_ - Hash of the file contents.
- `is_exiftool` _bool_ - Whether EXIFTool or Python fallback was used.
- `is_duplicate` _bool_ - Whether this file is marked as duplicate.
- `foremost_comment` _str | None_ - Optional comment from Foremost.
- `more_metadata` _dict | None_ - Additional JSON metadata.
- `image` _Image_ - Relationship to the parent Image.
- `hash_entries` _List[FileHash]_ - Minimal hash entries for efficient duplicate detection,
  used for cross-image duplicate lookups.
- `duplicate_memberships` _List[DuplicateMember]_ - Association entries linking
  this file to its duplicate groups.
- `duplicate_groups` _List[DuplicateGroup]_ - All DuplicateGroup objects this
  file belongs to. viewonly=True ensures membership is managed via
  DuplicateMember.

#### validate\_file\_name

```python
@validates('file_name')
def validate_file_name(key, value)
```

#### validate\_file\_type

```python
@validates('file_type')
def validate_file_type(key, value)
```

#### validate\_file\_extension

```python
@validates('file_extension')
def validate_file_extension(key, value)
```

#### validate\_file\_mime

```python
@validates('file_mime')
def validate_file_mime(key, value)
```

#### validate\_file\_path

```python
@validates('file_path')
def validate_file_path(key, value)
```

#### validate\_file\_hash

```python
@validates('file_hash')
def validate_file_hash(key, value)
```

#### validate\_foremost\_comment

```python
@validates('foremost_comment')
def validate_foremost_comment(key, value)
```

### FileHash

```python
class FileHash(Base)
```

Represents a minimal hash entry for a carved file, used for efficient
duplicate detection across one or multiple images.

This table stores only the file ID, its hash and the associated image ID,
allowing fast lookups when checking for duplicates. It is designed to be
memory-efficient and performant for cross-image duplicate searches.

**Attributes**:

- `id` _int_ - Primary key.
- `file_id` _int_ - Foreign key linking to the File object.
- `file_hash` _str_ - Hash of the file contents.
- `image_id` _int_ - Foreign key linking to the parent Image.
- `file` _File_ - Relationship back to the File object.
- `image` _Image_ - Relationship back to the Image object.

## Image

# parser/

# report/