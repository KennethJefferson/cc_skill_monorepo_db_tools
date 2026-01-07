# Database Tools Mono-Repo

A collection of Claude Code skills for database format identification, routing, and extraction. Designed for course knowledge synthesis workflows where database content needs to be converted to text-readable formats for LLM processing.

## Skills

### db-identify

Identifies database file formats by scanning magic bytes and file signatures.

- **Input**: Any database file
- **Output**: Format type, version, confidence level, DBeaver CLI compatibility
- **Use case**: First step when encountering unknown database files

### db-router

Routes database files to the appropriate extraction method based on identification.

- **Input**: Identification result from db-identify
- **Output**: Routing decision (DBeaver CLI or extractor skill)
- **Use case**: Decision logic between DBeaver and custom extractors

### db-extractor-sqlite

Extracts SQLite database content to text-readable formats.

- **Input**: SQLite database file (.db, .sqlite, .sqlite3)
- **Output**: CSV, JSON, or Markdown files
- **Use case**: Convert SQLite databases to formats suitable for LLM context

### db-extractor-mysql

Extracts MySQL database content to text-readable formats.

- **Input**: MySQL connection string (`mysql://user:pass@host:port/database`)
- **Output**: CSV, JSON, or Markdown files
- **Use case**: Convert MySQL databases to formats suitable for LLM context

## Workflow

```
Unknown database file
         │
         ▼
  ┌─────────────┐
  │ db-identify │
  └──────┬──────┘
         │
         ▼
  ┌─────────────┐
  │  db-router  │
  └──────┬──────┘
         │
    ┌────┴────┐
    ▼         ▼
 DBeaver   db-extractor-*
   CLI        skill
```

## Supported Formats

| Format | DBeaver CLI | Extractor Skill |
|--------|-------------|-----------------|
| SQLite | Yes | db-extractor-sqlite (available) |
| MySQL | Yes | db-extractor-mysql (available) |
| MS Access | Yes | Planned |
| dBase/DBF | Yes | Planned |
| H2 | Yes | Planned |
| Firebird | Yes | Planned |
| Berkeley DB | No | Planned |
| Redis RDB | No | Planned |

## Requirements

- Python 3.8+
- **db-extractor-sqlite**: No external dependencies (stdlib only)
- **db-extractor-mysql**: `mysql-connector-python`

```bash
pip install mysql-connector-python
```

## License

MIT
