<!-- markdownlint-disable -->

# Hardening Report: rjtngit--nunit-html-action/v2.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **rjtngit--nunit-html-action/v2.0.0** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml composite step uses a mutable tag rather than a 40-char commit SHA: `uses: actions/setup-python@v6`.

Locations:

- `action.yml:15`

### script-injection (severity: high)

Rule (a): GitHub expressions interpolated directly into run: script in step 'Run python script': `python -m pip install -r ${{ github.action_path }}/requirements.txt` and `python ${{ github.action_path }}/main.py ${{ inputs.inputXmlPath }} ${{ inputs.outputHtmlPath }}`. Inputs should be passed via env: and expanded double-quoted (optional outputHtmlPath via ${OUTPUT_HTML_PATH:+"$OUTPUT_HTML_PATH"}).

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
index 37ccf2d..b870eca 100644
--- a/action.yml
+++ b/action.yml
@@ -11,15 +11,36 @@ inputs:
 runs:
   using: "composite"
   steps:
     - name: Set up Python
       uses: actions/setup-python@v6
       with:
         python-version: "3.x"
     - name: Run python script
       shell: bash
+      env:
+        ACTION_PATH: ${{ github.action_path }}
+        INPUT_XML_PATH: ${{ inputs.inputXmlPath }}
+        OUTPUT_HTML_PATH: ${{ inputs.outputHtmlPath }}
       run: |
-        python -m pip install -r ${{ github.action_path }}/requirements.txt
-        python ${{ github.action_path }}/main.py ${{ inputs.inputXmlPath }} ${{ inputs.outputHtmlPath }}
+        python -m pip install -r "$ACTION_PATH/requirements.txt"
+        python "$ACTION_PATH/main.py" "$INPUT_XML_PATH" ${OUTPUT_HTML_PATH:+"$OUTPUT_HTML_PATH"}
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

Pinned actions/setup-python to ece7cb06caefa5fff74198d8649806c4678c61a1 (v6). Moved github.action_path, inputs.inputXmlPath, and inputs.outputHtmlPath into env, and the script now uses them as double-quoted variables. The optional outputHtmlPath is passed as ${OUTPUT_HTML_PATH:+"$OUTPUT_HTML_PATH"} so that no argument is passed when it's empty. This is the same change the previous harden made.

