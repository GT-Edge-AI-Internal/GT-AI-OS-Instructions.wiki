# GT AI OS Instructions Wiki Authoring Guide

This wiki currently serves both Gen 2 and Gen 3 during the migration period.

## Index files

- `_index.json` keeps the live Gen 2 tenant navigation
- `_super-admin-index.json` keeps the live Gen 2 control-panel navigation
- `_gt3-index.json` is the Gen 3 tenant navigation
- `_gt3-super-admin-index.json` is the Gen 3 control-panel navigation

## Naming rules

- `getting-started` is a special legacy slug that maps to `Home.md`
- other slugs flatten into a single wiki filename
- example: `agents/creating` becomes `Agents-Creating.md`
- example: `gen3/chat/using-datasets` becomes `Gen3-Chat-Using-Datasets.md`

## Migration rule

Do not delete or rename live Gen 2 pages while Gen 2 consumers are still active. Add Gen 3 pages and index updates in parallel, then retire Gen 2 content in a later cleanup phase.
