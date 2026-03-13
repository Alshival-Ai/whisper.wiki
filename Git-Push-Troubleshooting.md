## Git Push Troubleshooting

Last updated: 2026-03-13

### Symptom

- `git push` hangs or times out.
- `git status -sb` shows `main...origin/main [gone]`.

### Why this happens

- Local branch tracks `origin/main`, but the remote branch does not exist yet.
- Git is configured to use Git Credential Manager, but no usable GitHub credentials are available for push.

### How to fix

1. Verify auth in GitHub CLI:

```powershell
gh auth status
```

2. Configure git to use GitHub CLI credentials for `github.com`:

```powershell
gh auth setup-git
```

3. Push and set upstream:

```powershell
git push -u origin main
```

### Notes

- `origin/main [gone]` by itself does not block push. It usually means remote branch is missing and first push must create it.
- If SSH is used, make sure a GitHub SSH key is added; otherwise you may see `Permission denied (publickey)`.
