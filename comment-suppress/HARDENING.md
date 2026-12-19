<!-- markdownlint-disable -->

# Hardening Report: Metbcy--bomdrift--comment-suppress/v0.9.9

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **Metbcy--bomdrift--comment-suppress/v0.9.9** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml composite step references an action by a mutable tag instead of a full 40-char commit SHA: `uses: sigstore/cosign-installer@v3`.

Locations:

- `action.yml:49`

### script-injection (severity: high)

Sub-rule (a): a GitHub Actions expression is interpolated directly into a run: block: `run: ${{ github.action_path }}/entrypoint.sh`. Use the GITHUB_ACTION_PATH env var instead, e.g. `run: "$GITHUB_ACTION_PATH/entrypoint.sh"`.

Locations:

- `action.yml:52`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/comment-suppress/action.yml b/comment-suppress/action.yml
index 03250fa..357c7a5 100644
--- a/comment-suppress/action.yml
+++ b/comment-suppress/action.yml
@@ -45,12 +45,12 @@ inputs:
 runs:
   using: composite
   steps:
     - name: Install cosign (for release signature verification)
       if: inputs.verify-signatures == 'true'
       uses: sigstore/cosign-installer@v3
     - name: Run bomdrift comment-suppress
       shell: bash
-      run: ${{ github.action_path }}/entrypoint.sh
+      run: '"$GITHUB_ACTION_PATH/entrypoint.sh"'
       env:
         BASELINE_PATH: ${{ inputs.baseline-path }}
         VERIFY_SIGNATURES: ${{ inputs.verify-signatures }}

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, prior-fix

**Notes:**

Pinned sigstore/cosign-installer@v3 to 398d4b0eeef1380460a10c8013a76f728fb906ac (# v3). Replaced run: ${{ github.action_path }}/entrypoint.sh with a quoted "$GITHUB_ACTION_PATH/entrypoint.sh" (shell: bash), re-applying the prior harden fix. No use of the action's own ref or repository found in the action files.

