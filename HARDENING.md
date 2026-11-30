<!-- markdownlint-disable -->

# Hardening Report: Metbcy--bomdrift/v0.9.9

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **Metbcy--bomdrift/v0.9.9** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml composite steps reference actions by mutable tag rather than 40-char commit SHA: `uses: actions/checkout@v4` (x2), `uses: anchore/sbom-action/download-syft@v0`, `uses: sigstore/cosign-installer@v3`, `uses: github/codeql-action/upload-sarif@v3`.

Locations:

- `action.yml:318`
- `action.yml:327`
- `action.yml:339`
- `action.yml:343`
- `action.yml:407`

### unpinned-uses (severity: high)

comment-suppress/action.yml references `uses: sigstore/cosign-installer@v3` by mutable tag rather than commit SHA.

Locations:

- `comment-suppress/action.yml:49`

### script-injection (severity: high)

Rule (a): a GitHub expression is placed straight into a run: block: `run: ${{ github.action_path }}/entrypoint.sh` in the 'Run bomdrift' step. Pass it in as an env var, or use the runner-provided "$GITHUB_ACTION_PATH/entrypoint.sh", quoted.

Locations:

- `action.yml:347`

### script-injection (severity: high)

Rule (a): a GitHub expression is placed straight into a run: block: `run: ${{ github.action_path }}/entrypoint.sh` in the 'Run bomdrift comment-suppress' step. Use "$GITHUB_ACTION_PATH/entrypoint.sh" instead, quoted.

Locations:

- `comment-suppress/action.yml:52`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection

**Notes:**

Pinned all of these to full commit SHAs, keeping the tag in a trailing comment: actions/checkout@v4 (both uses), anchore/sbom-action/download-syft@v0, sigstore/cosign-installer@v3 (in action.yml and in comment-suppress/action.yml) and github/codeql-action/upload-sarif@v3. In both 'Run bomdrift' steps, I replaced the `${{ github.action_path }}/entrypoint.sh` expression with the quoted "$GITHUB_ACTION_PATH/entrypoint.sh". Both steps use shell: bash, so the quoted form is safe there. One extra change beyond the listed findings: in entrypoint.sh, resolve_tag() used GITHUB_ACTION_REF to choose which upstream Metbcy/bomdrift release to download. On the mirror that ref is the mirror's own ref, so it would quietly fall back to the 'latest' upstream release. I set it to the upstream release v0.9.9 instead. Nothing was run to test these changes.

