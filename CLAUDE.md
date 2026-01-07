# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a mono-repo containing Claude Code skills for database format identification, routing, and extraction. The skills follow SRP (Single Responsibility Principle) and work together in a pipeline:

```
db-identify → db-router → db-extractor-*
```

## Architecture

### Skill Pipeline

| Skill | Purpose | Responsibility |
|-------|---------|----------------|
| **db-identify** | "What is this file?" | Detects DB format via magic bytes/signatures |
| **db-router** | "What do I do with it?" | Routes to DBeaver CLI or extractor skill |
| **db-extractor-sqlite** | "Extract the data" | Converts SQLite → CSV/JSON/Markdown |
| **db-extractor-mysql** | "Extract the data" | Converts MySQL → CSV/JSON/Markdown |

### Decision Flow

1. **db-identify** scans file header for magic bytes (high confidence) or falls back to extension hints (low confidence)
2. **db-router** checks if DBeaver CLI supports the format:
   - If yes → use DBeaver CLI
   - If no + skill available → use db-extractor-* skill
   - If no + skill unavailable → report skill needs to be built
3. **db-extractor-sqlite** exports tables to text formats for LLM processing

### Supported Formats

DBeaver-supported: sqlite, mysql, access, dbf, h2, firebird, derby
Needs custom extractor: berkeleydb, redis-rdb

### Available Extractors

| Format | Skill | Status |
|--------|-------|--------|
| SQLite | db-extractor-sqlite | Available |
| MySQL | db-extractor-mysql | Available |
| Others | db-extractor-* | Planned |

## Commands

### db-identify
```bash
python db-identify/scripts/db_identify.py database.file          # Human output
python db-identify/scripts/db_identify.py database.file --json   # JSON for piping
python db-identify/scripts/db_identify.py --list-formats         # Show detectable formats
```

### db-router
```bash
# From identification JSON (typical workflow)
python db-router/scripts/db_route.py --json '{"format": "sqlite", "dbeaver_supported": true}'

# Identify + route in one step
python db-router/scripts/db_route.py --file database.db

# View routing table
python db-router/scripts/db_route.py --list-routes
```

### db-extractor-sqlite
```bash
python db-extractor-sqlite/scripts/db_extract.py course.db                    # CSV output
python db-extractor-sqlite/scripts/db_extract.py course.db -f markdown        # Markdown tables
python db-extractor-sqlite/scripts/db_extract.py course.db -f json            # JSON output
python db-extractor-sqlite/scripts/db_extract.py course.db -f all --schema    # All formats + schema
python db-extractor-sqlite/scripts/db_extract.py course.db --tables users,posts  # Specific tables
```

### db-extractor-mysql
```bash
# Connection string format: mysql://user:pass@host:port/database
python db-extractor-mysql/scripts/db_extract.py mysql://root:pass@localhost:3306/mydb           # CSV output
python db-extractor-mysql/scripts/db_extract.py mysql://user:pass@host/db -f markdown           # Markdown tables
python db-extractor-mysql/scripts/db_extract.py mysql://user:pass@host/db -f json               # JSON output
python db-extractor-mysql/scripts/db_extract.py mysql://user:pass@host/db -f all --schema       # All formats + schema
python db-extractor-mysql/scripts/db_extract.py mysql://user:pass@host/db --tables users,posts  # Specific tables
```

### Full Pipeline
```bash
# Step 1: Identify
IDENT=$(python db-identify/scripts/db_identify.py mystery.db --json)

# Step 2: Route
python db-router/scripts/db_route.py --json "$IDENT"

# Step 3: Execute based on decision
# → use_dbeaver: run DBeaver CLI
# → use_skill: run db-extractor-* script
```

## Extending

To add support for a new DBeaver-incompatible format:

1. Add signature to `db-identify/scripts/db_identify.py` in `SIGNATURES` list
2. Add skill mapping to `db-router/scripts/db_route.py` in `EXTRACTOR_SKILLS`
3. Create new `db-extractor-{format}/` skill directory with extraction script
4. Update `SKILL_STATUS` in db_route.py from "planned" to "available"

## Dependencies

- Python 3.8+
- **db-extractor-sqlite**: No external packages (uses stdlib sqlite3)
- **db-extractor-mysql**: Requires `mysql-connector-python`

```bash
# For MySQL extraction
pip install mysql-connector-python
```
