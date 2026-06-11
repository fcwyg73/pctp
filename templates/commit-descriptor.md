```json commit-descriptor
{
  "version": "commit-descriptor-v1",
  "repo": "<repo-alias>",
  "expected_files": [
    "<path>"
  ],
  "commit_message": "<concise message>",
  "push": "after_commit"
}
```

Notes:

- `expected_files` should match the accepted diff.
- Use `push: "after_commit"` as the normal closeout default.
- Use `push: "skip"` only for an explicit no-push choice.
- The descriptor should enable an operator action, not automatic commit or push.
