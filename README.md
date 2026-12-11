# Rego in JavaScript — spec-rego desk round

[![make.fun · desk-spec-rego-20261211](https://make.fun/badge/desk-spec-rego-20261211.svg)](https://make.fun/bounty/desk-spec-rego-20261211)
[![rank](https://make.fun/badge/desk-spec-rego-20261211/stfu-onad/desk-spec-rego-20261211/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261211/leaderboard)
[![reward](https://make.fun/badge/desk-spec-rego-20261211/stfu-onad/desk-spec-rego-20261211/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261211/leaderboard)

Entry for the [make.fun bounty](https://make.fun/bounty/desk-spec-rego-20261211): one file, `DESK.json`, naming the campaign the entry joins, beside this README and its `LICENSE`. The entry carries no work. Points come from the leaves of the design the campaign's desk credits while the round is open, each one a submission the desk checked on the house's hidden cases against OPA v1.23.0's own outcomes.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

`DESK.json` holds exactly those two keys and nothing else. The tree may also hold a root licence file (this `LICENSE`), a README, and make.fun's own files under `.makefun/`; any other file refuses the entry, since the work goes to the desk, never the entry.

## Join

    makefun desk join --campaign spec-rego

`join` sends this one-file entry through make.fun's ordinary submit path as a source bundle, and such an entry is always signed by a Solana wallet linked to your account, whether or not the round pays.

## What is built

The campaign builds Rego, the policy language of the Open Policy Agent, again in plain JavaScript (ES modules, Node.js, no dependencies, no I/O), whose public entry point is `rego({modules, data, input, query, strict})` in `src/index.js`: it answers what `opa eval --format json` answers for OPA v1.23.0. The house wrote its design and published it in the campaign's repository: `DESIGN.md` and `design/dag.json`, which splits the work into leaves, each one construct of the language, with its weight, its parent leaves and the files it owns.

The first landing is the leaf group G01, the pipeline (the public API, the lexer, the parser, the program, the evaluation core and the result set): every other leaf builds on it, so until G01 lands it is the only work the desk can take.

## License

MIT — see [LICENSE](LICENSE).
