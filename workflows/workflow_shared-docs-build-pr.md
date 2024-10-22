# `_shared-docs-build-pr.yml`
## Ansible collection docs build (PR)

### Jobs
| ID  | Name | Permissions |
| --- | ---- | ----------- |
| `build-ansible-docs` | Build Ansible Docs | <ul><li><strong>contents</strong>: <code>read</code></li> |

<hr />

### Inputs
| Name (✅required) | Type | Default | Description |
| ----------------- | ---- | ------- | ----------- |
| `collection-name` | string | <code>${{ github.event.repository.name }}</code> | The collection name in the form namespace.collection. |
| `collection-path` | string |  | This is the relative path component of the collection in question, for example community/general. |
| `python` | string | <code>3.13</code> | The version of Python to install. |
| `ansible-ref` | string | <code>stable-2.18</code> | The ref from which to install ansible, for example "stable-2.14" or "milestone". |
| `init-dest-dir` | string |  | A directory relative to the checkout where the init process has already been run. |
| `init-lenient` | boolean | <code>False</code> | Use the lenient option during build init. Has no effect if init-dest-dir is supplied.<br />This is only passed to the HEAD build. The BASE build always runs with `true`.<br /> |
| `init-fail-on-error` | boolean | <code>False</code> | Use the fail-on-error option during build init. Has no effect if init-dest-dir is supplied.<br />This is only passed to the HEAD build. The BASE build always runs with `false`.<br /> |
| `init-antsibull-docs-version` | string |  | The version of antsibull-docs to use during build init. Has no effect if init-dest-dir is supplied.<br />If not supplied, the latest version from PyPI is used. If supplied, must be a git ref from the antsibull-docs repository.<br /> |
| `init-antsibull-docs-repository` | string | <code>ansible-community/antsibull-docs</code> | When init-antsibull-docs-version is specified, this is the GitHub repository to which init-antsibull-docs-version refers.<br />Has no effect if init-dest-dir is supplied, or if init-antsibull-docs-version is not supplied.<br /> |
| `init-index-rst-source` | string |  | Copy the provided file to `rst/index.rst` intead of templating a default one.<br /> |
| `init-project` | string |  | Sets the `project` value in the Sphinx configuration.<br /> |
| `init-copyright` | string |  | Sets the `copyright` value in the Sphinx configuration.<br /> |
| `init-title` | string |  | Sets the `title` and `html_short_title` values in the Sphinx configuration.<br />If `init-html-short-title` is also specified, only `title` will be set to the value<br />specified here.<br /> |
| `init-html-short-title` | string |  | Sets the `html_short_title` value in the Sphinx configuration. If not specified,<br />the value of `init-title` will be used.<br /> |
| `init-extra-conf` | string |  | A newline separated list of `key=value` entries that will be added to the generated<br />`conf.py`.<br /> |
| `init-extra-html-context` | string |  | A newline separated list of `key=value` entries that will be added to the generated<br />`conf.py` in `html_context`<br /> |
| `init-extra-html-theme-options` | string |  | A newline separated list of `key=value` entries that will be added to the generated<br />`conf.py` in `html_theme_options`<br /> |
| `init-append-conf-py` | string |  | If provided, this text will be appended to the generated `conf.py` as-is.<br /> |
| `artifact-name` | string | <code>${{ github.event.repository.name }}_docs_${{ github.event.pull_request.head.sha }}</code> | The name of the artifact to upload. |
| `diff-size-limit` | number | <code>60000</code> | The max size of the diff, past which it will be truncated. |
| `sort-files` | boolean | <code>True</code> | If true, sort the trimmed and rendered list of files. |
| `render-file-line` | string | <code>> * \`$<status>\` $<path_tail></code> | A template used to render each line of the file list as markdown. This will be processed as a JavaScript regex replace string,<br />and the following named capture groups can be referenced:<br />- $<status> -- the single character "status" letter in the file list, like "A" or an added file or "M" for a modified file.<br />- $<path_stub> -- the part of the path that will be discarded in the "trimmed" file list.<br />- $<path_tail> -- the relative part of the path; this can be used to concatenate to a URL to create links to the published site.<br /><br />Note that literal $ characters must be escaped as $$ and literal backslashes must be escaped as \\<br /> |
| `render-diff-truncate-text` | string | <code>**The diff output was truncated because it exceeded the maximum size.**</code> | Markdown text to be used if the diff text was truncated. It will be available in the render-diff template. |
| `render-diff` | string | ✳ _see `action.yml` for full default value_ | A template used to render the diff output as markdown. It will be interpreted as a pseudo-JavaScript template literal and the following<br />variables are available for ${var} interpolation:<br />- ${diff} -- the diff text<br />- ${truncated_msg} -- empty if the diff is not truncated, otherwise the value of render-diff-truncate-text<br /> |
| `extra-collections` | string |  | A space separated list of additional collections to install prior to building the documentation. |
| `provide-link-targets` | string |  | A newline separated list of link targets that should not cause reference errors. A small RST file will be created during the build which contains these labels. |
| `intersphinx-links` | string |  | A newline separated list of entries to add to the intersphinx_mapping in the generated conf.py.<br />Use the syntax `identifier:https://server/path` to add the identifier `identifier` with URL<br />`https://server/path`.<br /> |
| `squash-hierarchy` | boolean | <code>False</code> | If 'true', the collection documentation will be created at top-level and not in a subdirectory `namespace/collection_name/`.<br />Has no effect if init-dest-dir is supplied.<br /> |

<hr />

### Secrets
| Name (✅required) | Description |
| ----------------- | ----------- |

<hr />

### Outputs
| Name | Description |
| ---- | ----------- |
| `artifact-name` | The same artifact name as passed in, available as an output. |
| `artifact-url` | The URL to the build artifacts. |
| `changed` | If false, the PR does not change the documentation. |
| `diff` | The diff between the base and head of the PR. |
| `diff-truncated` | If true, the diff was truncated because it exceeded the max size. |
| `diff-rendered` | The markdownr rendered diff between the base and head of the PR. |
| `diff-files` | The raw file list from the diff output. |
| `diff-files-trimmed` | The file list from the diff with the paths trimmed. |
| `diff-files-rendered` | The markdown rendered file list from the diff. |
