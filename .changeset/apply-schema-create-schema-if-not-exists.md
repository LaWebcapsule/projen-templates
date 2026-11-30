---
"@wbce/projen-d9": patch
---

Run the schema migration with `CREATE SCHEMA IF NOT EXISTS`, so `apply-schema` no longer fails with `schema "tiger_data" already exists` when the target schema belongs to an extension.
