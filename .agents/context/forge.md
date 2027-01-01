# Forge Context

**Purpose**: Preserves the GitHub project profile that the forge bundle
skills read before any change-request operation.

## Provider profile

- **provider**: GitHub
- **reference**: `.agents/references/github.reference.md`
- **host**: github.com
- **project**: ChristopherZhong/comics
- **default_branch**: main
- **protected_branches**: main, enforced by the active "Protected Branch"
  repository ruleset (`~DEFAULT_BRANCH`); the legacy branch-protection API
  is empty.
- **change_request_template**: none (no `.github/pull_request_template.md`
  exists in this repository)
- **dependency_installer**: `npm ci --legacy-peer-deps`

## Authorization

- **CLI**: `gh` is authenticated as ChristopherZhong over HTTPS with an
  OAuth token (verified with `gh auth status` during onboarding).
- **MCP**: no forge MCP server is connected in this session; the CLI is
  the active path.
