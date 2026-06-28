# fasmg test suite

Fixtures for exercising `fasmg.tmLanguage.json` and, optionally, the real
`fasmg` assembler.

- `pass/` — source files that are **valid** fasmg. The assembler should accept
  them with no errors, and the grammar should tokenize them without producing
  any `invalid.illegal.*` scopes.
- `fail/` — source files that are **invalid**. The assembler should reject
  them, and where the failure is a syntactic one the grammar should surface
  an `invalid.illegal.*` scope.

## Naming

`<short_description>.<fasmg-version>.g`

- `<fasmg-version>` tracks the oldest fasmg version the test is known to
  apply to. fasmg does **not** use semver — it prints a freeform token after
  `flat assembler  version g.` (e.g. `l4gs`). Use that token verbatim.
- When language behaviour changes in a later release, add a new file rather
  than editing an existing one — the old one documents the previous
  behaviour, and the suffix makes it clear which version it targets.
- The binary currently lives at
  `C:\git\~tgrysztar\fasmg\core\fasmg.exe`, reporting version `l4gs`.

## Running

From the repository root, run the low-cost syntax and generator checks first:

```sh
python3 -m py_compile scripts/*.py
python3 scripts/gen_all.py --lint
```

`gen_all.py --lint` regenerates the TextMate and Notepad++ outputs under
`dist/` from `scripts/spec.py`, then validates every regex pattern in
`dist/fasmg.tmLanguage.json`.

To validate the fixtures against a real fasmg executable, run:

```sh
python3 scripts/validate.py --fasmg /path/to/fasmg
```

If `--fasmg` is omitted, `validate.py` searches the documented local Windows
paths and `PATH`. The script:

1. Assembles every `pass/*.g` and asserts exit code 0.
2. Assembles every `fail/*.g` and asserts exit code ≠ 0.

A future TextMate-tokenization check could additionally assert that `pass/`
fixtures produce no `invalid.*` scopes, while each `fail/` file with a matching
`.expect` sidecar produces the listed scope.
