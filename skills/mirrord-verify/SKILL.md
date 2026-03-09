---
name: mirrord-verify
description: Verify PRs by running relevant e2e tests against real Kubernetes environments via mirrord and posting structured results as a PR comment. Use when the user wants to verify a PR, run e2e tests against a live cluster, or post mirrord verification results.
metadata:
  author: MetalBear
  version: "1.0"
---

# mirrord Verify Skill

## Purpose

Verify that a PR does not break existing functionality by running relevant e2e tests against a real Kubernetes environment via mirrord, then posting results as a PR comment.

## When to Use This Skill

Trigger on prompts like:
- "Verify this PR with mirrord"
- "Run e2e tests against staging for this PR"
- "mirrord verify"
- "Post mirrord test results on this PR"
- "Check if this PR breaks anything in staging"

## Critical First Steps

**Step 1: Load the comment template**
Read the comment template from this skill's `references/` directory:
- `references/comment-template.md` - PR comment markdown template

**Step 2: Verify prerequisites**
```bash
# Check mirrord is installed
mirrord --version

# Check gh CLI is authenticated
gh auth status

# Check kubectl access
kubectl cluster-info

# Check we're on a PR branch
gh pr view --json number,headRefName,baseRefName
```

If any prerequisite fails, help the user fix it before proceeding.

**Step 3: Check for repo configuration**
Look for `.mirrord/verify.json` in the repo root. If it exists, use it. If not, ask the user for:
- Target workload (e.g., `deployment/api-server`)
- Namespace (e.g., `staging`)
- Test command (e.g., `npm test`, `pytest`, `cargo test`)

## Workflow

### Phase 1: Analyze the PR

Get the PR context and identify what changed:

```bash
# Get PR details
gh pr view --json number,title,headRefName,baseRefName,files

# Get the diff to understand what changed
gh pr diff
```

Analyze the changed files to understand:
- Which API routes, handlers, or services were modified
- Which components, pages, or workflows were affected
- Any database queries, schema changes, or configuration changes

### Phase 2: Find Relevant Tests

Search the repository for e2e tests related to the changed code:

1. **Check config first**: If `.mirrord/verify.json` exists, use `test_patterns` to locate tests
2. **Convention-based discovery**: Look for test files matching common patterns:
   - `**/*.e2e.ts`, `**/*.e2e.test.ts`
   - `**/e2e/**/*.test.ts`, `**/e2e/**/*.spec.ts`
   - `**/*.integration.test.*`
   - `**/test/e2e/**`
   - `**/__tests__/e2e/**`
3. **Relevance filtering**: Match test files to changed code by:
   - Shared directory paths (test next to source)
   - Import analysis (test imports changed module)
   - Route/endpoint matching (test hits changed API path)
   - Filename similarity (e.g., `users.ts` changed, `users.e2e.test.ts` exists)

If no relevant tests are found, inform the user and ask if they want to run all e2e tests instead.

### Phase 3: Run Tests via mirrord

Start a mirrord session and run the tests:

```bash
# Option A: Using mirrord exec with the test command
mirrord exec --target <target> -n <namespace> -- <test-command> <test-files>

# Option B: If a mirrord config file exists
mirrord exec --config-file .mirrord/mirrord.json -- <test-command> <test-files>
```

Capture the test output, including:
- Pass/fail status for each test
- HTTP requests made (method, path, status code, response time)
- Any error messages or stack traces
- Total execution time

### Phase 4: Post PR Comment

Format the results using the comment template from `references/comment-template.md` and post it:

```bash
gh pr comment <PR_NUMBER> --body "<formatted-comment>"
```

**Important formatting rules:**
- Use the mirrord logo from: `https://raw.githubusercontent.com/metalbear-co/mirrord/main/images/logo.svg`
- Show a metadata table with target, namespace, cluster, branch, and timestamp
- Show a results summary table with pass/fail icons, test names, status, and timing
- Include expandable response details for each test using `<details>` tags
- Add the footer: `Verified with [mirrord](https://mirrord.dev) - traffic intercepted from \`<target>\` in \`<namespace>\``

If a previous mirrord verify comment exists on the PR, consider editing it instead of creating a new one:
```bash
# Find existing comment
gh api repos/{owner}/{repo}/issues/{pr}/comments --jq '.[] | select(.body | contains("mirrord verify")) | .id'

# Update existing comment
gh api repos/{owner}/{repo}/issues/{pr}/comments/{comment_id} -X PATCH -f body="<new-body>"
```

## Configuration File Format

`.mirrord/verify.json`:
```json
{
  "target": "deployment/api-server",
  "namespace": "staging",
  "test_command": "npm test",
  "test_patterns": ["**/*.e2e.ts", "**/e2e/**/*.test.ts"],
  "mirrord_config": ".mirrord/mirrord.json",
  "timeout": 120
}
```

| Field | Description | Required |
|-------|-------------|----------|
| `target` | Kubernetes workload to mirror (e.g., `deployment/api-server`) | Yes |
| `namespace` | Kubernetes namespace | Yes |
| `test_command` | Command to run tests (e.g., `npm test`, `pytest`) | Yes |
| `test_patterns` | Glob patterns for finding e2e test files | No |
| `mirrord_config` | Path to mirrord config file | No |
| `timeout` | Max seconds for the test run (default: 120) | No |

## Handling Test Results

### All tests pass
Post a positive comment with all green checkmarks. This signals the PR is safe to merge from an integration perspective.

### Some tests fail
Post the comment showing which tests failed with details. Highlight whether failures are in changed code paths (likely regressions) or unrelated (likely pre-existing issues or flaky tests).

### Tests cannot run
If mirrord cannot connect or tests fail to start, post a comment explaining the issue and suggesting fixes (e.g., check cluster access, verify target exists, check mirrord config).

## Example Interaction

**User:** "Verify this PR with mirrord"

**Response:**
1. Check prerequisites (mirrord, gh, kubectl)
2. Read PR diff to understand changes
3. Find related e2e tests
4. Ask user to confirm: "Found 3 related e2e tests. Target: `deployment/api-server` in `staging`. Run them?"
5. Execute tests via `mirrord exec`
6. Post formatted PR comment with results
7. Report summary to user: "Posted verification results: 3 tests, 2 passed, 1 failed"

## Response Guidelines

1. **Always confirm before running tests** - Show the user which tests will run and against which target
2. **Be transparent about test discovery** - Explain how tests were matched to the PR changes
3. **Handle failures gracefully** - Distinguish between test failures, infrastructure issues, and mirrord issues
4. **Keep the PR comment clean** - Use the template consistently, update rather than duplicate comments
5. **Report timing** - Include how long the verification took
