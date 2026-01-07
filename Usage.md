# Usage Guide

## Quick Start

### Identify a Database

```bash
python db-identify/scripts/db_identify.py mystery.db
```

Output:
```
File: mystery.db
Size: 12.0 KB

Format: sqlite
Version: 3.x
Confidence: high (signature detection)
DBeaver supported: Yes
```

### Route to Extraction Method

```bash
# Using identification JSON
python db-identify/scripts/db_identify.py mystery.db --json | \
  python db-router/scripts/db_route.py --json -

# Or in one step
python db-router/scripts/db_route.py --file mystery.db
```

### Extract SQLite to Text

```bash
# Extract all tables to Markdown (best for LLM context)
python db-extractor-sqlite/scripts/db_extract.py course.db -f markdown --schema

# Extract specific tables to JSON
python db-extractor-sqlite/scripts/db_extract.py app.db -f json --tables users,posts
```

## db-identify

### CLI Options

```
python db_identify.py DATABASE [OPTIONS]

Arguments:
  DATABASE              Database file to identify

Options:
  -j, --json            Output as JSON (for piping to db-router)
  -l, --list-formats    List all detectable formats
```

### Detection Methods

| Method | Confidence | Description |
|--------|------------|-------------|
| Signature | High | Magic bytes at file start |
| Extension | Low | File extension fallback |

### Example JSON Output

```json
{
  "format": "sqlite",
  "version": "3.x",
  "detection_method": "signature",
  "confidence": "high",
  "dbeaver_supported": true,
  "file_info": {
    "name": "course.db",
    "size_bytes": 12288,
    "size_human": "12.0 KB"
  }
}
```

## db-router

### CLI Options

```
python db_route.py [OPTIONS]

Options:
  -f, --file PATH       Database file (runs db-identify first)
  -j, --json JSON       Identification JSON from db-identify
  --format FORMAT       Database format directly
  --dbeaver-supported   true/false
  --output-json         Output routing decision as JSON
  -l, --list-routes     Show routing table
```

### Decision Types

| Decision | Meaning | Action |
|----------|---------|--------|
| `use_dbeaver` | DBeaver CLI supported | Use DBeaver for extraction |
| `use_skill` | Skill available, DBeaver not | Use db-extractor-* skill |
| `skill_needed` | No DBeaver, skill not ready | Need to build extractor |
| `unknown_format` | Unidentified format | Manual investigation |

## db-extractor-sqlite

### CLI Options

```
python db_extract.py DATABASE [OPTIONS]

Arguments:
  DATABASE              Path to SQLite database file

Options:
  -o, --output DIR      Output directory (default: ./extracted)
  -f, --format FORMAT   csv|json|markdown|all (default: csv)
  --tables TABLES       Comma-separated table list
  --exclude TABLES      Tables to skip
  --schema              Include _schema.md documentation
  --max-rows N          Row limit for markdown (default: 100)
  -q, --quiet           Suppress progress output
```

### Output Formats

| Format | Best For | Token Usage |
|--------|----------|-------------|
| CSV | Data analysis, spreadsheets | Low |
| JSON | Structured processing, APIs | Medium |
| Markdown | LLM context, human reading | Medium |

### Output Structure

Single format:
```
output/
├── table1.csv
└── table2.csv
```

All formats with schema:
```
output/
├── _schema.md
├── csv/
│   ├── table1.csv
│   └── table2.csv
├── json/
│   └── ...
└── markdown/
    └── ...
```

## db-extractor-mysql

### CLI Options

```
python db_extract.py CONNECTION [OPTIONS]

Arguments:
  CONNECTION            MySQL connection string: mysql://user:pass@host:port/database

Options:
  -o, --output DIR      Output directory (default: ./extracted)
  -f, --format FORMAT   csv|json|markdown|all (default: csv)
  --tables TABLES       Comma-separated table list
  --exclude TABLES      Tables to skip
  --schema              Include _schema.md documentation
  --max-rows N          Row limit for markdown (default: 100)
  --charset CHARSET     Character set (default: utf8mb4)
  --timeout SECONDS     Connection timeout (default: 30)
  -q, --quiet           Suppress progress output
```

### Connection String Format

```
mysql://[user[:password]@]host[:port]/database
```

Examples:
- `mysql://root:password@localhost:3306/mydb` - Full format with port
- `mysql://root@localhost/mydb` - No password (empty)
- `mysql://user:pass@db.example.com/production` - Remote host

### Example Usage

```bash
# Extract all tables to CSV (default)
python db-extractor-mysql/scripts/db_extract.py mysql://root:pass@localhost/mydb

# Extract to Markdown (best for LLM context)
python db-extractor-mysql/scripts/db_extract.py mysql://user:pass@host/db -f markdown --schema

# Specific tables only
python db-extractor-mysql/scripts/db_extract.py mysql://user:pass@host/db --tables users,posts
```

### Special Characters in Password

URL-encode special characters in passwords:
- `@` → `%40`
- `:` → `%3A`
- `/` → `%2F`

Example: Password `p@ss:word` → `mysql://user:p%40ss%3Aword@host/db`

## Common Workflows

### Course Material Extraction

```bash
# Full workflow: identify → route → extract
python db-identify/scripts/db_identify.py course.db --json > /tmp/id.json
python db-router/scripts/db_route.py --json "$(cat /tmp/id.json)"

# If sqlite and extraction recommended:
python db-extractor-sqlite/scripts/db_extract.py course.db \
  -f markdown --schema -o ./course_content
```

### Large Database Handling

```bash
# Limit rows in markdown output
python db-extractor-sqlite/scripts/db_extract.py large.db \
  -f markdown --max-rows 50 --tables important_table
```

### Selective Table Extraction

```bash
# Only specific tables
python db-extractor-sqlite/scripts/db_extract.py app.db \
  --tables users,posts,comments

# Exclude system tables
python db-extractor-sqlite/scripts/db_extract.py app.db \
  --exclude sqlite_sequence,migrations
```

### MySQL Database Extraction

```bash
# Extract MySQL database to Markdown with schema
python db-extractor-mysql/scripts/db_extract.py \
  mysql://user:pass@localhost:3306/course_db \
  -f markdown --schema -o ./mysql_content

# Extract specific tables from remote MySQL
python db-extractor-mysql/scripts/db_extract.py \
  mysql://readonly:pass@db.example.com/production \
  --tables users,courses,enrollments -f json
```
