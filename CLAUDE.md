# CLAUDE.md

## Run and test

```bash
uv run pytest tests/                 # what CI runs (test.yml)
uv run tally --help                  # every command; `tally explain <merchant> -vv <config>` shows which rule matched
```

- Run tally through `uv run tally`, not `python -m tally`, so it uses the locked env from `uv.lock`.
- Add tests for new analyzer features to `tests/test_analyzer.py`.

## HTML report

- Check report changes in a real browser (Playwright MCP) before committing. Unit tests don't render it.
- Fast loop: `uv run tally run --no-embedded-html -o /tmp/dev-report/spending.html <config>` writes the
  CSS, JS (Vue app) and data as separate files. Edit `spending_report.css` / `.js` and refresh; no rebuild.

## Config compatibility

- Users keep `settings.yaml` across upgrades, so new versions must still read old files. If a breaking
  change is unavoidable, add an automatic migration in `src/tally/config_loader.py`.
- Document every new option in `config/settings.yaml.example`.
- Users run tally through AI agents that follow `tally workflow` and the `tally init` starter files in
  `src/tally/cli.py`. Update them when a user-facing feature changes what the agent should do.

## Errors

The tool must be usable without external docs, because an agent often drives it. Every error says what
to do next, with a concrete fix where possible (e.g. `Add: columns:\n  description: "{field} ..."`).
`tally diag` is the debugging entry point; extend it when you add config surface.

## Commits and releases

- Reference the issue with `Fixes #<n>` so it closes on merge.
- Release only through the workflow: `gh workflow run release.yml -f release_notes="..."`. Don't tag or
  create releases by hand. Notes cover user-facing changes only (features with examples, fixes,
  improvements). The workflow appends install instructions.
