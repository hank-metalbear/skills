# mirrord-verify

Verify PRs by running relevant e2e tests against real Kubernetes environments via mirrord, then post structured results as a PR comment.

## What it does

This skill helps AI agents:
- **Analyze** a PR's changed files to identify affected functionality
- **Find** relevant e2e tests in the repository
- **Run** those tests via mirrord against a live cluster target
- **Post** a formatted PR comment showing pass/fail results with response details

## Example prompts

```
"Verify this PR with mirrord"

"Run the related e2e tests against staging and post results"

"mirrord verify this PR against deploy/api-server in staging"
```

## How it works

1. Reads the PR diff to understand what changed
2. Finds related e2e tests (by convention, config, or code analysis)
3. Starts a mirrord session targeting a real cluster workload
4. Runs e2e tests through the mirrord session
5. Collects results (pass/fail, HTTP status codes, timing)
6. Posts a structured PR comment with a results summary

## Prerequisites

- `mirrord` CLI installed
- `gh` CLI authenticated
- `kubectl` access to the target cluster
- A PR branch checked out

## Configuration

Create `.mirrord/verify.json` in your repo root:

```json
{
  "target": "deployment/api-server",
  "namespace": "staging",
  "test_command": "npm test",
  "test_patterns": ["**/*.e2e.ts", "**/e2e/**/*.test.ts"],
  "mirrord_config": ".mirrord/mirrord.json"
}
```

## Learn more

- [mirrord Documentation](https://mirrord.dev/docs/)
- [mirrord exec Reference](https://mirrord.dev/docs/reference/cli/mirrord-exec/)
