## evalfirst

**Stop coding agents from shipping costly mistakes.** Automated CLI checks
and skills that verify AI-written changes before production.

Each check is a gate: it runs the agent's change through the real engine and
answers `pass`, `fail` or `blocked` with that engine's numbers, instead of
asking a model to review its own work. When it cannot measure, it blocks
instead of guessing.

### Gates

- **[db-guard](https://github.com/evalfirst/db-guard)** (v0.2.0): plans an
  agent's new SQL and migrations on a local PostgreSQL 18 loaded with your real
  schema and scrubbed statistics, zero rows, no production access. On a 1.37 GB
  database its verdicts matched the live server on 20 of 20 statements.
  [Benchmark and limits](https://evalfirst.ai/gates/db-guard/)

```sh
uv tool install git+https://github.com/evalfirst/db-guard.git@v0.2.0
```

[evalfirst.ai](https://evalfirst.ai) · maintained by [Kirill Semenov](https://kirillsemenov.com)
