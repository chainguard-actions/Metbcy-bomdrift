<!-- markdownlint-disable -->

# Hardening Report: Metbcy--bomdrift--comment-suppress/v0.9.9

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **Metbcy--bomdrift--comment-suppress/v0.9.9** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml uses a composite step pinned to a mutable tag, not a full 40-character commit SHA: `uses: sigstore/cosign-installer@v3`. Pin it to a commit SHA, e.g. `sigstore/cosign-installer@<sha> # v3`.

Locations:

- `action.yml:52`

### script-injection (severity: high)

Rule (a), direct expression interpolation: the 'Run bomdrift comment-suppress' step puts a GitHub Actions expression straight into its run: script: `run: ${{ github.action_path }}/entrypoint.sh`. Pass it through an env var or use the shell-provided path, and quote it: `run: "$GITHUB_ACTION_PATH/entrypoint.sh"`.

Locations:

- `action.yml:55`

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

Pinned sigstore/cosign-installer to 398d4b0eeef1380460a10c8013a76f728fb906ac # v3. Replaced the inline ${{ github.action_path }} in run: with quoted "$GITHUB_ACTION_PATH/entrypoint.sh" (bash shell), re-applying the prior harden. No mirror ref/repository usage found in the action files.

