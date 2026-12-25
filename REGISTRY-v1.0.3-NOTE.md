# Registry manifest: repository block for v1.0.3

`server.json` in this repository is an exact copy of the manifest published to the Official MCP Registry as `com.signalforgeapps/signalforge-mcp` version `1.0.2`. It intentionally has no `repository` field yet, because the GitHub repository URL is not live.

Once the GitHub account and repository exist, publish **v1.0.3** with these changes:

1. Set `"version": "1.0.3"`.
2. Add this top-level `repository` block (sibling of `name`, `version`, `remotes`, `icons`), replacing the placeholders with the real owner and repository name:

```json
"repository": {
  "url": "https://github.com/<GITHUB_OWNER>/<REPO_NAME>",
  "source": "github"
}
```

Optional fields allowed by the registry schema (2025-12-11): `id` (the numeric GitHub repository ID, from `gh api repos/<owner>/<repo> --jq '.id'`) and `subfolder` (only if the docs live in a subfolder of a monorepo). Neither is required; `url` and `source` are the required fields.

3. Validate, then publish with the existing registry publisher, and confirm the registry shows 1.0.3 as latest with the repository link.

Do not add the block before the repository is public, or the registry entry will point to a missing page.
