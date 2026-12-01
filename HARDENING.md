<!-- markdownlint-disable -->

# Hardening Report: rjtngit--nunit-html-action/v1.0.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **rjtngit--nunit-html-action/v1.0.2** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The composite step uses a mutable tag instead of a full 40-character commit SHA: `uses: actions/setup-python@v4`. Pin it to a commit SHA.

Locations:

- `action.yml:15`

### script-injection (severity: high)

Sub-rule (a): GitHub Actions expressions are placed straight into the 'Run python script' run: block. Offending lines: `python -m pip install -r ${{ github.action_path }}/requirements.txt` and `python ${{ github.action_path }}/main.py ${{ inputs.inputXmlPath }} ${{ inputs.outputHtmlPath }}`. Whoever calls the action controls inputs.inputXmlPath and inputs.outputHtmlPath, so shell metacharacters in them run as commands. Fix: pass the values in through env: (e.g. INPUT_XML_PATH, OUTPUT_HTML_PATH, and use $GITHUB_ACTION_PATH). Then quote them: "$GITHUB_ACTION_PATH/main.py" "$INPUT_XML_PATH" ${OUTPUT_HTML_PATH:+"$OUTPUT_HTML_PATH"}.

Locations:

- `action.yml:21`
- `action.yml:22`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.inputXmlPath }}" appears directly in run: block of step "Run python script"; move to env: map

Locations:

- `action.yml:22`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.outputHtmlPath }}" appears directly in run: block of step "Run python script"; move to env: map

Locations:

- `action.yml:22`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index a1a3711..0c2c5ce 100644
--- a/action.yml
+++ b/action.yml
@@ -11,15 +11,35 @@ inputs:
 runs:
   using: "composite"
   steps:
     - name: Set up Python
       uses: actions/setup-python@v4
       with:
         python-version: "3.x"
     - name: Run python script
       shell: bash
+      env:
+        INPUT_XML_PATH: ${{ inputs.inputXmlPath }}
+        OUTPUT_HTML_PATH: ${{ inputs.outputHtmlPath }}
       run: |
-        python -m pip install -r ${{ github.action_path }}/requirements.txt
-        python ${{ github.action_path }}/main.py ${{ inputs.inputXmlPath }} ${{ inputs.outputHtmlPath }}
+        python -m pip install -r "$GITHUB_ACTION_PATH/requirements.txt"
+        python "$GITHUB_ACTION_PATH/main.py" "$INPUT_XML_PATH" ${OUTPUT_HTML_PATH:+"$OUTPUT_HTML_PATH"}
 branding:
   icon: "file"
   color: "green"

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, static-inline-injection, prior-fix

**Notes:**

Pinned actions/setup-python to 7f4fc3e22c37d6ff65e88745f38bd3157c663f7c (v4). Moved inputs.inputXmlPath/outputHtmlPath into env (INPUT_XML_PATH, OUTPUT_HTML_PATH), replaced github.action_path with quoted $GITHUB_ACTION_PATH, and used ${OUTPUT_HTML_PATH:+"$OUTPUT_HTML_PATH"} so the optional argument is omitted when empty (matches the previous harden).

