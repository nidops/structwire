# Changelog

## 1.0.1

- Fix YAML merge precedence with PyYAML 6.0.4. When merged mappings share a
  key, the first mapping supplies its value. Explicit keys override inherited keys.
- Preserve enum key types during YAML merges and allow a quoted `"<<"` key
  alongside a merge directive.
- Report a schema error when a YAML mapping recursively merges itself.

## 1.0.0

- Schema-defined binary encoding and decoding with Python and YAML layouts.
- Named catalogs, numeric scaling, raw conversion and trailing payload fields.
