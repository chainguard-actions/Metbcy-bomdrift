<!-- markdownlint-disable -->

# Hardening Report: Metbcy--bomdrift/v0.9.9

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **Metbcy--bomdrift/v0.9.9** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml composite steps use tag refs instead of full 40-char commit SHAs: 'uses: actions/checkout@v4' (twice), 'uses: anchore/sbom-action/download-syft@v0', 'uses: sigstore/cosign-installer@v3', 'uses: github/codeql-action/upload-sarif@v3'.

Locations:

- `action.yml:294`
- `action.yml:303`
- `action.yml:316`
- `action.yml:320`

### script-injection (severity: high)

Rule (a): the 'Run bomdrift' step puts an expression straight into the run: line: 'run: ${{ github.action_path }}/entrypoint.sh'. Pass it through env instead and quote it, e.g. env ACTION_PATH: ${{ github.action_path }} with run: "$ACTION_PATH/entrypoint.sh".

Locations:

- `action.yml:324`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index d2960c4..8a66b83 100644
--- a/action.yml
+++ b/action.yml
@@ -286,6 +286,23 @@ inputs:
 runs:
   using: composite
   steps:
     # Two sibling checkouts at fixed paths under $GITHUB_WORKSPACE. The
     # path: parameter is required to be a relative subpath of the workspace
     # by actions/checkout, so we use opaque names (`__bomdrift_before`,
@@ -296,7 +313,7 @@ runs:
 
     - name: Checkout after-ref (PR head, default)
       if: inputs.after-sbom == ''
       uses: actions/checkout@v4
       with:
         ref: ${{ inputs.after-ref }}
         path: __bomdrift_after
@@ -305,7 +322,7 @@ runs:
 
     - name: Checkout before-ref (PR base, default)
       if: inputs.before-sbom == ''
       uses: actions/checkout@v4
       with:
         ref: ${{ inputs.before-ref }}
         path: __bomdrift_before
@@ -318,15 +335,15 @@ runs:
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
@@ -381,7 +398,7 @@ runs:
     # would 422 from the GitHub API.
     - name: Upload SARIF to Code Scanning
       if: inputs.upload-to-code-scanning == 'true' && inputs.output == 'sarif'
       uses: github/codeql-action/upload-sarif@v3
       with:
         sarif_file: ${{ github.workspace }}/bomdrift.sarif
         category: bomdrift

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

I fixed all four findings. The changes went into action.yml and entrypoint.sh. Nothing was run or tested.

- **unpinned-uses:** I pinned each action to a full commit SHA, keeping the tag as a comment. I looked each SHA up rather than guessing:
  - actions/checkout v4 (both uses) → 11d5960a326750d5838078e36cf38b85af677262
  - anchore/sbom-action/download-syft v0 → e22c389904149dbc22b58101806040fa8d37a610
  - sigstore/cosign-installer v3 → 398d4b0eeef1380460a10c8013a76f728fb906ac
  - github/codeql-action/upload-sarif v3 → 74c1aea9df7c0f02e9b7bfe4a8935abf2e5e3aa6
- **script-injection:** The 'Run bomdrift' step now runs `"$GITHUB_ACTION_PATH/entrypoint.sh"` (quoted, bash) instead of putting `${{ github.action_path }}` straight into the command. This is the same change the previous harden made. It reads the runner's built-in `GITHUB_ACTION_PATH` variable, so no new env entry was needed.
- **prior-fix (entrypoint.sh):** I re-applied the earlier change. `resolve_tag()` now always uses the upstream release `v0.9.9` instead of `GITHUB_ACTION_REF`. That variable holds the mirror's own ref, so a commit pin of the mirror would have made the script fall back to bomdrift's latest release instead of v0.9.9.

