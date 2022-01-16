# `ansible-docs-build-diff`
## Calculate diff output between two Ansible docs builds

Compare two builds of docs (HTML files) and produce diff output.

Please note that the input directories might be modified, as some files will be deleted.


### Inputs
| Name (✅required) | Default | Description |
| ----------------- | ------- | ----------- |
| `build-html-a`✅ |  | The path to the HTML files (set A). |
| `build-html-b`✅ |  | The path to the HTML files (set B). |
| `diff-size-limit` | <code>60000</code> | The maximum size of the diff output. Larger output will be truncated. |
| `sort-files` | <code>true</code> | If true, sort the trimmed and rendered list of files. |
| `render-file-line` | <code>> * \`$<status>\` $<path_tail></code> | A template used to render each line of the file list as markdown. This will be processed as a JavaScript regex replace string,<br />and the following named capture groups can be referenced:<br />- $<status> -- the single character "status" letter in the file list, like "A" or an added file or "M" for a modified file.<br />- $<path_stub> -- the part of the path that will be discarded in the "trimmed" file list.<br />- $<path_tail> -- the relative part of the path; this can be used to concatenate to a URL to create links to the published site.<br /><br />Note that literal $ characters must be escaped as $$ and literal backslashes must be escaped as \\<br /> |
| `render-diff-truncate-text` | <code>**The diff output was truncated because it exceeded the maximum size.**</code> | Markdown text to be used if the diff text was truncated. It will be available in the render-diff template. |
| `render-diff` | ✳ _see `action.yml` for full default value_ | A template used to render the diff output as markdown. It will be interpreted as a pseudo-JavaScript template literal and the following<br />variables are available for ${var} interpolation:<br />- ${diff} -- the diff text<br />- ${truncated_msg} -- empty if the diff is not truncated, otherwise the value of render-diff-truncate-text<br /> |

<hr />

### Outputs
| Name | Description |
| ---- | ----------- |
| `diff` | The diff text. |
| `truncated` | Will be 'true' if the output was truncated, otherwise 'false'. |
| `files-raw` | The unmodified diff file list output. |
| `files-trimmed` | The diff output with paths trimmed to be relative to the doc root. |
| `files-rendered` | The markdown rendered file list of files. |
| `diff-rendered` | The markdown rendered diff output. |
