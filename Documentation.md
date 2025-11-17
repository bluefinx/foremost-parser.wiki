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

## base.py

Provides the SQLAlchemy declarative base for defining ORM models.

## duplicate.py

Defines the ORM models for storing duplicate file groups in the database.

This module provides two main classes:

1. DuplicateGroup: Represents a group of files that share the same hash,
   effectively capturing all duplicates across one or multiple images.
2. DuplicateMember: Association table linking files to their duplicate group,
   implementing a many-to-many relationship between File and DuplicateGroup.

The design avoids storing redundant pairwise duplicates, instead
grouping duplicates together, which simplifies queries and reporting.

### duplicate_group_image_association

```python
duplicate_group_image_association
```

### DuplicateGroup

```python
class DuplicateGroup(Base)
```

ORM model for a group of duplicate files.

Each DuplicateGroup represents a set of files that share the same hash.
A DuplicateGroup can be linked to multiple images via a Many-to-Many
relationship, allowing cross-image duplicate tracking.

**Attributes**:

- `id` _int_ - Primary key of the duplicate group.
- `file_hash` _str_ - Hash value shared by all files in this group.
- `members` _List[DuplicateMember]_ - Association entries linking files to this group.
- `members_files` _List[File]_ - All File objects in this group, accessible
  via the DuplicateMember association. viewonly=True ensures changes
  are managed via DuplicateMember.
- `images` _List[Image]_ - All Image objects containing files in this group.
  Managed via the Many-to-Many association table `duplicate_group_image_association`.

### DuplicateMember 

```python
class DuplicateMember(Base)
```

Association table linking files to duplicate groups.

Each entry represents one file being a member of a duplicate group.

**Attributes**:

- `group_id` _int_ - Foreign key to DuplicateGroup.id.
- `file_id` _int_ - Foreign key to File.id.
- `group` _DuplicateGroup_ - Relationship back to the duplicate group.
- `file` _File_ - Relationship back to the File object.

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

## image.py

Defines the ORM model for storing forensic images processed by Foremost.

Each image record stores metadata about the image file itself and
information about the Foremost scan, including version, scan timestamps
and the number of files recovered.

### Image

```python
class Image(Base)
```

Represents a forensic image in the database.

This class stores all metadata related to a source image that was parsed
by Foremost, including file counts, timestamps, and tool versions. It also
manages relationships to carved files, their minimal hash entries, and any
duplicate groups associated with this image.

**Attributes**:

- `id` _int_ - Primary key.
- `image_name` _str | None_ - Name of the image.
- `image_size` _int | None_ - Size of the image in bytes.
- `exiftool_version` _str | None_ - Version of EXIFTool used.
- `original_output_dir` _str | None_ - Original Foremost output directory.
- `foremost_version` _str | None_ - Version of Foremost used.
- `foremost_scan_start` _datetime | None_ - Start timestamp of the Foremost scan.
- `foremost_scan_end` _datetime | None_ - End timestamp of the Foremost scan.
- `foremost_files_total` _int | None_ - Total number of files recovered by Foremost.
- `files` _List[File]_ - All File objects carved from this image.
  Cascade ensures that deleting an Image deletes its Files and
  related DuplicateMember entries automatically.
- `hash_entries` _List[FileHash]_ - Minimal hash entries for all Files,
  used for efficient duplicate detection.
- `duplicate_groups` _List[DuplicateGroup]_ - All DuplicateGroups that
  contain files from this image. Managed via the
  Many-to-Many association table `duplicate_group_image_association`.

#### validate\_image\_name

```python
@validates('image_name')
def validate_image_name(key, value)
```

#### validate\_exiftool\_version

```python
@validates('exiftool_version')
def validate_exiftool_version(key, value)
```

#### validate\_original\_output\_dir

```python
@validates('original_output_dir')
def validate_original_output_dir(key, value)
```

#### validate\_foremost\_invocation

```python
@validates('foremost_invocation')
def validate_foremost_invocation(key, value)
```

#### validate\_foremost\_version

```python
@validates('foremost_version')
def validate_foremost_version(key, value)
```

# parser/

## audit_file.py

## duplicates.py

Provides functions to detect duplicate files based on their SHA-256 hashes
and store the duplicate relationships in the database.

The module handles:

- Intra-image duplicate detection: compares files within the same image.
- Cross-image duplicate detection (planned): compares files across all images.
- Creation of DuplicateGroup entries for each hash shared by multiple files.
- Linking DuplicateGroups to images via an association table.
- Creation of DuplicateMember entries for each file in a group.

### detect\_duplicates

```python
def detect_duplicates(session: Session, image_id: int, cross_image: bool)
```

Detects duplicate files based on their hashes and stores them in the database.

Compares file hashes to identify duplicates within a single image
or, optionally, across multiple images. It creates duplicate groups and links
files to these groups in the database.

**Arguments**:

- `session` _Session_ - SQLAlchemy database session used to query and update records.
- `image_id` _int_ - ID of the image whose files should be checked for duplicates.
- `cross_image` _bool_ - If True, duplicates will be checked across all images;
  if False, only within the given image.

**Returns**:

  None


**Raises**:

- `Exception` - If the database session is None or if an error occurs during duplicate detection.

## indv_files.py



# report/