<!-- markdownlint-disable -->

# Hardening Report: Metbcy--bomdrift/v0.9.9

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **Metbcy--bomdrift/v0.9.9** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml uses actions by mutable tag instead of a full 40-character commit SHA: 'uses: actions/checkout@v4' (twice), 'uses: anchore/sbom-action/download-syft@v0', 'uses: sigstore/cosign-installer@v3', 'uses: github/codeql-action/upload-sarif@v3'.

Locations:

- `action.yml:320`
- `action.yml:329`
- `action.yml:341`
- `action.yml:345`

### script-injection (severity: high)

Rule (a): a GitHub expression is placed directly inside a run: script in the 'Run bomdrift' step: 'run: ${{ github.action_path }}/entrypoint.sh'. Pass it through env instead (for example ACTION_PATH: ${{ github.action_path }}) and run "$ACTION_PATH/entrypoint.sh", or use the quoted "$GITHUB_ACTION_PATH/entrypoint.sh".

Locations:

- `action.yml:349`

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

I pinned every `uses:` in action.yml to a full commit SHA, with the tag kept as a comment: actions/checkout v4 (both places), anchore/sbom-action/download-syft v0, sigstore/cosign-installer v3 and github/codeql-action/upload-sarif v3. I also pinned cosign-installer the same way in comment-suppress/action.yml, which wasn't flagged but had the same problem. In the 'Run bomdrift' step of both action.yml files, I replaced the inline `${{ github.action_path }}/entrypoint.sh` with `'"$GITHUB_ACTION_PATH/entrypoint.sh"'`, as the previous harden did. I re-applied the previous change to entrypoint.sh: `resolve_tag` now uses the fixed upstream tag "v0.9.9" instead of `GITHUB_ACTION_REF`. On this mirror that variable names a mirror commit, which would have fallen back to downloading whatever bomdrift release is newest instead of v0.9.9. comment-suppress/entrypoint.sh already downloads upstream's latest release and never reads `GITHUB_ACTION_REF`, so I left it as upstream wrote it. Nothing was run or tested; these are file edits only.

