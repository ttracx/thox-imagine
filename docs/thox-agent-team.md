# THOX Agent Team Policy

This repository participates in the THOX GitHub agent-team operating model.

## Agent teams

- Issue Intake Team: triages new and reopened issues, applies routing labels, and identifies blockers.
- Resolver Team: may prepare safe code or documentation fixes on dedicated branches when an issue is explicitly eligible.
- PR Review Team: reviews pull requests for risk, tests, docs impact, and readiness.
- Merge Steward Team: may merge only after branch protection allows it and required checks pass.
- Branch Janitor Team: prunes merged same-repository branches after merge.

## Safe merge gates

A pull request is merge-eligible only when all of these are true:

1. The PR is open and not a draft.
2. The PR is not from an untrusted fork.
3. Required checks and statuses have completed successfully.
4. Branch protection allows the merge.
5. The PR has no blocking labels such as `do-not-merge`, `agent:blocked`, `human-required`, or `security:manual-review`.
6. Security-sensitive changes have explicit human approval.

If no checks/statuses are present, the merge is blocked until CI is configured or a human explicitly overrides repository policy.

## Branch pruning policy

After a PR is merged, only the merged same-repository source branch may be deleted. Default branches, protected branches, release branches, and fork branches must never be deleted by automation.

## Required workflow

The repository should contain `.github/workflows/thox-agent-team.yml` with issue, pull request, manual dispatch, scheduled review, and branch-pruning coverage.
