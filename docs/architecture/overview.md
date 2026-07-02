# Architecture Overview

Crispy Disco is designed as a modular local platform.

```text
Dashboard
   |
   |-- Auth API
   |-- Files API
   |-- Media API
   |-- Console API
   |
System Layer
   |-- Audio Engine
   |-- Scanner / Daemon
   |-- Migration Tools
   |
Database
   |-- Users
   |-- Media
   |-- Files
   |-- Settings
   |-- Queue State
```

## Design principles

- Local-first
- Service-oriented
- Database-backed
- Installer-friendly
- Automation-ready
- Expandable without forcing a rewrite
