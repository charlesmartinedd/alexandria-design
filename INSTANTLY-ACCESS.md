# Instantly API access

The Instantly API v2 credential is stored in GitHub as the repository secret
`INSTANTLY_API_KEY`. The credential must not be committed to this repository or
printed in build logs.

In GitHub Actions, expose it only to the step that needs it:

```yaml
env:
  INSTANTLY_API_KEY: ${{ secrets.INSTANTLY_API_KEY }}
```

For local development, copy `.env.example` to `.env` and obtain the credential
through Alexandria's Design's private credential handoff. The `.gitignore`
rules prevent local `.env` files from being committed.
