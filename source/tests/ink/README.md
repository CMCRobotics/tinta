# Ink test sources

These `.ink` files are the sources for the Lua stories in `tests/` with the same
names (for example `tests/tags.ink` becomes `tests/tags.lua`). The Lua files are
compiled JSON, so regenerate them when a source changes.

Compile with the inkjs compiler, then convert with the repo's converter:

    node compile.js tests/ink/<name>.ink <name>.json   # see below
    bash json_to_lua.sh <name>.json tests/<name>.lua

`compile.js` is a small wrapper around `new Compiler(text, options).Compile().ToJson()`
from `inkjs/full` (inkjs 2.4.0). It is not committed.

Expected behaviour was cross-checked against the inkjs runtime for every story here
except `list_random`. Its snapshot records Tinta's own PRNG output. inkjs (and
ink's C# runtime) use .NET `System.Random`, so the values differ and that snapshot
only checks determinism.

Scripted input for a story goes in `tests/<name>.input`.
