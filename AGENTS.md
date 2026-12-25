# Agent notes

This repository is data, not code: YAML records that are written to the
partbook server when merged into `main`. `README.md` is the manual; read its
**Changing data** and **Conventions** sections before adding or editing a
record.

## Adding a part

1. Find the closest existing part in `parts/` and copy its shape: field order,
   key pattern, name pattern.
2. Take every choice `value` verbatim from its template in `templates/`
   (`UNF #10-32`, not `#10-32`). When the value you need is missing, add it to
   the template's `choices` in the same change.
3. Run `check` (below) until it prints `ok`.

## Check

`check` validates keys, references and choice values. Run it with the version
pinned in `.github/actions/setup-partbook-sync/action.yml`:

```sh
go run github.com/team6083/partbook/cmd/partbook-sync@$(grep -o 'PARTBOOK_SYNC_VERSION: .*' .github/actions/setup-partbook-sync/action.yml | cut -d' ' -f2) check
```

It accepts a number field holding `1/2`; the inch convention in `README.md` is
yours to keep.

## Keys

A `key` is permanent once merged: changing it removes the old object. Pick it
with care on a new record, and leave keys of existing records as they are.
