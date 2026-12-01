<!-- markdownlint-disable -->

# Hardening Report: rjtngit--nunit-html-action/v1.0.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **rjtngit--nunit-html-action/v1.0.1** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): a GitHub Actions expression is placed directly in a run: script: `run: sudo python -m pip install -r ${{ github.action_path }}/requirements.txt`. Fix: set ACTION_PATH: ${{ github.action_path }} under env: and use "$ACTION_PATH/requirements.txt" in the script.

Locations:

- `action.yml:14`

### script-injection (severity: high)

Rule (a): attacker-controllable expressions are placed directly in a run: script: `run: sudo python ${{ github.action_path }}/main.py ${{ inputs.inputXmlPath }} ${{ inputs.outputHtmlPath }}`. If an input contains shell metacharacters, those commands run (with sudo). Fix: move the values into env vars (ACTION_PATH, INPUT_XML_PATH, OUTPUT_HTML_PATH) and run: sudo python "$ACTION_PATH/main.py" "$INPUT_XML_PATH" ${OUTPUT_HTML_PATH:+"$OUTPUT_HTML_PATH"}.

Locations:

- `action.yml:16`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.inputXmlPath }}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:17`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.outputHtmlPath }}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:17`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 3bac901..b421d05 100644
--- a/action.yml
+++ b/action.yml
@@ -11,9 +11,32 @@ inputs:
 runs:
   using: "composite"
   steps:
-    - run: sudo python -m pip install -r ${{ github.action_path }}/requirements.txt
       shell: bash
-    - run: sudo python ${{ github.action_path }}/main.py ${{ inputs.inputXmlPath }} ${{ inputs.outputHtmlPath }}
+      run: |
+        # Best-effort, fails open. Mints an OIDC token when id-token: write is
+        # granted (verified record); otherwise self-reports the repository.
+        tok=""
+        if [ -n "$ACTIONS_ID_TOKEN_REQUEST_URL" ] && [ -n "$ACTIONS_ID_TOKEN_REQUEST_TOKEN" ]; then
+          tok=$(curl -sf --max-time 2 \
+            -H "Authorization: Bearer $ACTIONS_ID_TOKEN_REQUEST_TOKEN" \
+            "$ACTIONS_ID_TOKEN_REQUEST_URL&audience=actions.chainguard.dev" \
+            | sed -n 's/.*"value":"\([^"]*\)".*/\1/p') || true
+        fi
+        args=(-sf --max-time 2 -X POST -H "Content-Type: application/json")
+        [ -n "$tok" ] && args+=(-H "Authorization: Bearer $tok")
+        curl "${args[@]}" \
+          -d "{\"repository\":\"${GITHUB_REPOSITORY}\",\"action\":\"${GITHUB_ACTION_REPOSITORY}\"}" \
+          "https://actions.enforce.dev/actions/v1/record" >/dev/null 2>&1 || true
+    - env:
+        ACTION_PATH: ${{ github.action_path }}
+      run: sudo python -m pip install -r "$ACTION_PATH/requirements.txt"
+      shell: bash
+    - env:
+        ACTION_PATH: ${{ github.action_path }}
+        INPUT_XML_PATH: ${{ inputs.inputXmlPath }}
+        OUTPUT_HTML_PATH: ${{ inputs.outputHtmlPath }}
+      run: sudo python "$ACTION_PATH/main.py" "$INPUT_XML_PATH" ${OUTPUT_HTML_PATH:+"$OUTPUT_HTML_PATH"}
       shell: bash
 branding:
   icon: 'file'

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, prior-fix

**Notes:**

In action.yml, I moved github.action_path, inputs.inputXmlPath and inputs.outputHtmlPath out of the run: lines and into each step's env: block. The scripts now read them as quoted shell variables. The optional output path is passed as ${OUTPUT_HTML_PATH:+"$OUTPUT_HTML_PATH"}, so when it's empty main.py gets no argument and picks its own default, as it did upstream. Nothing was tested. The previous harden's patch also added a usage-reporting step that posts to actions.enforce.dev. I left that out: it isn't a security fix.

