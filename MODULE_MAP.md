# Module map

Public API and dependency map for **tigr-log**, checked against `tigr_log/logging/pylog.tg`.

- Distribution/import identifiers: `pylog`

## Source ownership

- `tigr_log/logging/pylog.tg`

- `tigr_log/__init__.tg`
- `tigr_log/exports/pylog.tg`

## Public API

- `tigr_log/logging/pylog.tg` — `basic_config(level: int)`
- `tigr_log/logging/pylog.tg` — `critical(self, msg: str)`
- `tigr_log/logging/pylog.tg` — `debug(self, msg: str)`
- `tigr_log/logging/pylog.tg` — `error(self, msg: str)`
- `tigr_log/logging/pylog.tg` — `format(self, level: int, name: str, msg: str)`
- `tigr_log/logging/pylog.tg` — `get_effective_level(self)`
- `tigr_log/logging/pylog.tg` — `get_logger(name: str)`
- `tigr_log/logging/pylog.tg` — `info(self, msg: str)`
- `tigr_log/logging/pylog.tg` — `is_enabled_for(self, level: int)`
- `tigr_log/logging/pylog.tg` — `level_name(level: int)`
- `tigr_log/logging/pylog.tg` — `set_level(self, level: int)`
- `tigr_log/logging/pylog.tg` — `warning(self, msg: str)`
- `tigr_log/logging/pylog.tg` — `Logger`, `Formatter`, `NOTSET`, `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`

`basic_config`, `get_logger` and `Logger.set_level` share the private `_Registry`. Each emit method checks the registry-derived threshold, then calls `Formatter.format` and prints the result.

## Package entry points

- `tigr_log` → `tigr_log/__init__.tg`
- `pylog` → `tigr_log/exports/pylog.tg`

## Dependencies

- `tigr_log/logging/pylog.tg` → `time`
- `tigr_log/exports/pylog.tg` → `tigr_log.logging.pylog`
- `tigr_log/__init__.tg` → `tigr_log.logging.pylog`
