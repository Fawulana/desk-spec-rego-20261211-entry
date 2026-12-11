# Rego in JavaScript — desk entry

[![make.fun · desk-spec-rego-20261211](https://make.fun/badge/desk-spec-rego-20261211.svg)](https://make.fun/bounty/desk-spec-rego-20261211?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261211)
[![make.fun rank · desk-spec-rego-20261211](https://make.fun/badge/desk-spec-rego-20261211/Fawulana/desk-spec-rego-20261211-entry/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261211/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261211)
[![make.fun reward · desk-spec-rego-20261211](https://make.fun/badge/desk-spec-rego-20261211/Fawulana/desk-spec-rego-20261211-entry/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261211?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261211)

Entry for the Rego in JavaScript desk round opened Friday 11 December 2026 on
make.fun. The whole entry is one `DESK.json` naming the `spec-rego` campaign:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

The entry itself carries no work — it only joins the round. Points come from
leaves of the spec-rego design built on the campaign's desk, where each leaf
is checked on hidden cases against OPA v1.23.0's own outcomes, with no
regression and through a code quality gate. The first landing is leaf group G01, the pipeline — the public
API, lexer, parser, program, evaluation core, and result set — on which every
other leaf builds.

## Run

See how the campaign takes work:

```sh
node cli/makefun.mjs desk next --campaign spec-rego
```

That prints the allowed paths, the open unit, and the head to build from once
the campaign has a repository. Leaves are then sent to the desk one submission
at a time; this repository only joins the round.
