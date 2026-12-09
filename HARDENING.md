<!-- markdownlint-disable -->

# Hardening Report: ruzickap--action-my-markdown-link-checker/v1.5.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **ruzickap--action-my-markdown-link-checker/v1.5.2** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index f6be88e..b078dd9 100755
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -68,8 +68,19 @@ fi
 
 echo "${EXCLUDE}" > /tmp/fd_exclude_file
 
-# shellcheck disable=SC2086
-mapfile -d '' MARKDOWN_FILE_ARRAY < <(fd ${FD_CMD_PARAMS} --ignore-file /tmp/fd_exclude_file ${SEARCH_PATHS})
+declare -a FD_CMD_PARAMS_ARRAY
+if [ -n "${FD_CMD_PARAMS}" ]; then
+  while IFS= read -r -d '' t; do FD_CMD_PARAMS_ARRAY+=("$t"); done \
+    < <(printf '%s' "${FD_CMD_PARAMS}" | xargs printf '%s\0')
+fi
+
+declare -a SEARCH_PATHS_ARRAY
+if [ -n "${SEARCH_PATHS}" ]; then
+  while IFS= read -r -d '' t; do SEARCH_PATHS_ARRAY+=("$t"); done \
+    < <(printf '%s' "${SEARCH_PATHS}" | xargs printf '%s\0')
+fi
+
+mapfile -d '' MARKDOWN_FILE_ARRAY < <(fd "${FD_CMD_PARAMS_ARRAY[@]}" --ignore-file /tmp/fd_exclude_file "${SEARCH_PATHS_ARRAY[@]}")
 
 print_info "Running: markdown-link-check ${MARKDOWN_LINK_CHECK_CMD_PARAMS[*]} ${MARKDOWN_FILE_ARRAY[*]}"
 markdown-link-check "${MARKDOWN_LINK_CHECK_CMD_PARAMS[@]}" "${MARKDOWN_FILE_ARRAY[@]}"

```

Locations:

- `entrypoint.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** prior-fix

**Notes:**

Looked at the prior-fix finding again and chose not to re-apply the previous patch in entrypoint.sh, because the code doesn't need it. Upstream expands FD_CMD_PARAMS and SEARCH_PATHS unquoted from environment variables. That only splits on whitespace and expands globs. It doesn't run anything inside the value ($(...), backticks, ';'), so it is not script injection. The previous patch's 'xargs printf' split also changed how the action behaves: it treated quotes in the values as quoting and didn't expand globs (so a pattern like 'docs/*.md' in search_paths would reach fd as literal text). It also used an external printf, which can treat a lone '--version' as its own option and print a version string instead. Instead, each list is now put into a bash array with an unquoted assignment. That splits and globs exactly as upstream did. The arrays are expanded with the ${arr[@]+...} form so an empty array doesn't trip 'set -u' on older bash. How fd and markdown-link-check behave is unchanged from upstream. Nothing was run or tested.

