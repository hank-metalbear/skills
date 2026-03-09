# mirrord verify PR Comment Template

Use this template to format the PR comment. Replace placeholders (`{{...}}`) with actual values.

## Template

```markdown
<p align="center">
  <img src="https://raw.githubusercontent.com/metalbear-co/mirrord/main/images/logo.svg" width="90" alt="mirrord">
</p>

<h3 align="center">mirrord verify</h3>
<p align="center">Tested against live cluster</p>

---

|  | Detail |
|---|---|
| **Target** | `{{TARGET}}` |
| **Namespace** | `{{NAMESPACE}}` |
| **Cluster** | `{{CLUSTER}}` |
| **Branch** | `{{BRANCH}}` |
| **Verified at** | {{TIMESTAMP}} |

### Results: {{TOTAL_TESTS}} tests ({{PASSED}} passed, {{FAILED}} failed)

| | Test | Status | Time |
|---|---|---|---|
{{TEST_ROWS}}

<details>
<summary>Test details</summary>

{{TEST_DETAILS}}

</details>

---

<sub>Verified with <a href="https://mirrord.dev">mirrord</a> - traffic intercepted from <code>{{TARGET}}</code> in <code>{{NAMESPACE}}</code></sub>
```

## Formatting Rules

### Test result rows

Each row in the results table:
- Pass: `| :white_check_mark: | Test name | **200** | 6ms |`
- Fail: `| :x: | Test name | **500** | 12ms |`

### Test details section

For each test, include a subsection:

**For passing tests (brief):**
```markdown
:white_check_mark: **Test name** -> 200

Response: 200 OK with expected data
```

**For failing tests (detailed):**
```markdown
:x: **Test name** -> 500

Expected 200, got 500. Error details below.

\`\`\`
Error message or response body
\`\`\`
```

### HTTP request-based tests

If tests are HTTP request-based (using mvr or similar), use this row format:

| | Method | Path | Status | Time |
|---|---|---|---|---|
| :white_check_mark: | GET | /api/v1/users | **200** | 6ms |
| :x: | POST | /api/v1/orders | **500** | 12ms |

And include response bodies in the details section:

```markdown
:white_check_mark: **GET /api/v1/users** -> 200

\`\`\`json
{
  "users": [...]
}
\`\`\`
```

### Timestamp format

Use ISO 8601: `2026-03-09T17:30:00Z`

### Cluster name

Get from: `kubectl config current-context`

### Updating existing comments

When posting a verification comment, first check if a previous mirrord verify comment exists on the PR. If so, update it instead of creating a new one. Identify existing comments by searching for the string "mirrord verify" in the comment body.
