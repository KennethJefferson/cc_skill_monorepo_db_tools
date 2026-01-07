# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-01-06

### Added
- **db-extractor-mysql**: MySQL extraction skill
  - Connection string format: `mysql://user:pass@host:port/database`
  - Export to CSV, JSON, and Markdown formats
  - Schema documentation with MySQL extras (engine, auto-increment)
  - Binary data handling (BLOB → placeholder)
  - Configurable charset and connection timeout
  - Requires `mysql-connector-python` package

### Changed
- Updated db-router with MySQL skill mapping and availability
- Updated db-identify with MySQL in DBeaver support list
- Updated documentation (README, Usage, CLAUDE.md)

---

## [1.0.0] - 2026-01-06

### Added
- **db-identify**: Database format identification skill
  - Magic byte signature detection for SQLite, MS Access, dBase/DBF, H2, Firebird, Berkeley DB, Redis RDB
  - File extension fallback detection
  - DBeaver CLI compatibility reporting
  - JSON output mode for pipeline integration
- **db-router**: Database routing decision skill
  - Routes to DBeaver CLI for supported formats
  - Routes to db-extractor-* skills for unsupported formats
  - Routing table with skill availability status
  - Integrated identification via --file option
- **db-extractor-sqlite**: SQLite extraction skill
  - Export to CSV, JSON, and Markdown formats
  - Schema documentation generation
  - Table filtering (include/exclude)
  - Row limiting for large tables
  - Zero external dependencies (stdlib only)
- Project documentation
  - README.md with overview and workflow diagram
  - Usage.md with detailed CLI reference
  - CLAUDE.md for Claude Code integration
  - Individual SKILL.md files for each skill
