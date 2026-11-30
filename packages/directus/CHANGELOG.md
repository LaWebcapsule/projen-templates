# @wbce/projen-directus

## 0.1.5

### Patch Changes

- e324642: Run the schema migration with `CREATE SCHEMA IF NOT EXISTS`, so `apply-schema` no longer fails with `schema "tiger_data" already exists` when the target schema belongs to an extension.

## 0.1.4

### Patch Changes

- ee3b9c9: Ensure `/app/extensions` exists in the Dockerfile builder stage, so the final stage's copy no longer fails when no extension is built.

## 0.1.3

### Patch Changes

- d998abb: Use `npm install` instead of `npm ci` in the Dockerfile builder stage, which failed with `Missing: sonic-boom@5.0.2 from lock file`.

## 0.1.2

### Patch Changes

- 1700a54: Build extensions in a multi-stage Dockerfile with the locked projen version, and generate a `.dockerignore`.

## 0.1.1

### Patch Changes

- 5e5ccc8: d9-plumbing: configurable common folder (`commonFolderName`, `COMMON_FOLDER_NAME`, `--common-folder`) and database port (`DB_PORT`, `--port`)

## 0.1.0

### Minor Changes

- 266e601: Add the `d9-to-cedar` and `cedar-to-d9` CLI commands, porting the Cedar permission
  translation validated in app-api2. `d9-to-cedar` generates one folder of Cedar policies per
  role from `directus_permissions.csv`; `cedar-to-d9` merges them back into the CSV and runs
  as part of `apply-schema` whenever a `./permissions` folder is present.

### Patch Changes

- b5f28f4: new save schema command

## 0.0.28

### Patch Changes

- Updated dependencies [e348f46]
  - @wbce/projen-d9-extension@0.0.15

## 0.0.27

### Patch Changes

- Rename the packages
- Updated dependencies
  - @wbce/projen-d9-extension@0.0.14

## 0.0.26

### Patch Changes

- 90807f3: add readmes
- da43e90: Modify gitignore to include email templates
- Updated dependencies [90807f3]
  - @wbce/projen-directus-extension@0.0.13

## 0.0.25

### Patch Changes

- Updated dependencies
  - @wbce/projen-directus-extension@0.0.12

## 0.0.24

### Patch Changes

- Updated dependencies
  - @wbce/projen-directus-extension@0.0.11

## 0.0.23

### Patch Changes

- Updated dependencies
  - @wbce/projen-directus-extension@0.0.10

## 0.0.22

### Patch Changes

- Updated dependencies
  - @wbce/projen-directus-extension@0.0.9

## 0.0.21

### Patch Changes

- Updated dependencies
  - @wbce/projen-directus-extension@0.0.8

## 0.0.20

### Patch Changes

- Add .env.local by default for docker compose mount

## 0.0.19

### Patch Changes

- Use a single admin email, not a random one

## 0.0.18

### Patch Changes

- add DS_store to gitignore

## 0.0.17

### Patch Changes

- 4dba439: fix launch of run and first-run task

## 0.0.16

### Patch Changes

- f07c9e2: fix launch of run and first-run task

## 0.0.15

### Patch Changes

- Modify install in pnpm workspace
- Updated dependencies
  - @wbce/projen-directus-extension@0.0.7
  - @wbce/projen-shared@0.0.3

## 0.0.14

### Patch Changes

- suite

## 0.0.13

### Patch Changes

- fix termination

## 0.0.12

### Patch Changes

- change the cli parser

## 0.0.11

### Patch Changes

- modify the cli command

## 0.0.10

### Patch Changes

- d067f04: add cli bin

## 0.0.9

### Patch Changes

- 1f46a4d: remove install override
- Updated dependencies [1f46a4d]
  - @wbce/projen-directus-extension@0.0.6

## 0.0.8

### Patch Changes

- 8931b87: Change install of pnpm in dockerfile

## 0.0.7

### Patch Changes

- 08bd82f: modify dockerfile

## 0.0.6

### Patch Changes

- Updated dependencies [5076652]
  - @wbce/projen-directus-extension@0.0.5

## 0.0.5

### Patch Changes

- ee7e7c7: add a github workflow for save pr

## 0.0.4

### Patch Changes

- 503bee2: use upgrade instead of dependabot
- Updated dependencies [503bee2]
  - @wbce/projen-shared@0.0.2
  - @wbce/projen-directus-extension@0.0.4

## 0.0.3

### Patch Changes

- b34fb4c: some updates
- Updated dependencies [b34fb4c]
  - @wbce/projen-directus-extension@0.0.3

## 0.0.2

### Patch Changes

- e0bb9f9: constructor parameters
- Updated dependencies [e0bb9f9]
  - @wbce/projen-directus-extension@0.0.2

## 0.0.1

### Patch Changes

- be5fcd1: first release
- Updated dependencies [be5fcd1]
  - @wbce/projen-directus-extension@0.0.1
  - @wbce/projen-shared@0.0.1
