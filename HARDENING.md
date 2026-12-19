<!-- markdownlint-disable -->

# Hardening Report: Metbcy--bomdrift/v0.9.9

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **Metbcy--bomdrift/v0.9.9** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

These composite action steps pin actions to version tags, not 40-char commit SHAs: `uses: actions/checkout@v4` (twice), `uses: anchore/sbom-action/download-syft@v0`, `uses: sigstore/cosign-installer@v3`, `uses: github/codeql-action/upload-sarif@v3`.

Locations:

- `action.yml:276`
- `action.yml:285`
- `action.yml:298`
- `action.yml:302`
- `action.yml:366`

### script-injection (severity: high)

Sub-rule (a): a GitHub Actions expression is placed directly inside a run: block: `run: ${{ github.action_path }}/entrypoint.sh`. Pass it through env instead and quote it, e.g. `run: "$GITHUB_ACTION_PATH/entrypoint.sh"`.

Locations:

- `action.yml:306`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index d2960c4..8a66b83 100644
--- a/action.yml
+++ b/action.yml
@@ -318,15 +318,15 @@ runs:
     # would lose those for no real gain.
     - name: Install Syft (for in-action SBOM generation)
       if: inputs.before-sbom == '' || inputs.after-sbom == ''
       uses: anchore/sbom-action/download-syft@v0
 
     - name: Install cosign (for release signature verification)
       if: inputs.verify-signatures == 'true'
       uses: sigstore/cosign-installer@v3
 
     - name: Run bomdrift
       shell: bash
-      run: ${{ github.action_path }}/entrypoint.sh
+      run: '"$GITHUB_ACTION_PATH/entrypoint.sh"'
       env:
         BEFORE_SBOM: ${{ inputs.before-sbom }}
         AFTER_SBOM: ${{ inputs.after-sbom }}

```

Locations:

- `action.yml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index 67eeff4..5b752af 100755
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -42,7 +42,9 @@ fail() {
 # repo's "latest" release.
 
 resolve_tag() {
-  local ref="${GITHUB_ACTION_REF:-}"
+  # Hardened mirror: GITHUB_ACTION_REF names a mirror ref, so pin to the
+  # upstream release this mirror version was built from.
+  local ref="v0.9.9"
   if [[ "$ref" =~ ^v[0-9]+\.[0-9]+\.[0-9]+$ ]]; then
     printf '%s' "$ref"
     return

```

Locations:

- `entrypoint.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, prior-fix

**Notes:**

Pinned actions/checkout (x2), anchore/sbom-action/download-syft, sigstore/cosign-installer, github/codeql-action/upload-sarif to resolved commit SHAs. Replaced inline ${{ github.action_path }} in run: with quoted "$GITHUB_ACTION_PATH/entrypoint.sh". Re-applied prior fix in entrypoint.sh: resolve_tag now uses upstream ref v0.9.9 instead of the mirror's GITHUB_ACTION_REF for downloading release binaries.

