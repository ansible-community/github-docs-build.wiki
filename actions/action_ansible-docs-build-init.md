# `ansible-docs-build-init`
## Initialize the environment for building Ansible docs

Sets up various requirements and preparation for building Ansible docs. Requires Python.

### Inputs
| Name (✅required) | Default | Description |
| ----------------- | ------- | ----------- |
| `dest-dir` | <code>${{ runner.temp }}/docsbuild</code> | The destination directory for preparing the build environment. Note that this must be within the Workspace for hashes to be calculated. |
| `collections` |  | Limit the docs build to one or more collections, in the form namespace.collection.<br />Multiple collections should be separated by spaces.<br />If this isn't limited, then all collections in the collections path will be included in the built docs.<br /> |
| `skip-init` | <code>false</code> | If 'true', dest-dir will be assumed to already be initialized, so this action will only install<br />antsibull-docs and the contents of the requirements.txt file in dest-dir.<br /> |
| `fail-on-error` | <code>false</code> | Corresponds to the --fail-on-error flag in antsibull-docs. Fails if plugins cannot be parsed.<br />Has no effect if skip-init is true.<br /> |
| `lenient` | <code>false</code> | Corresponds to the --lenient flag for antsibull-docs sphinx-init.<br />By default, the build process will fail on warnings unless this is set to 'true'.<br />Has no effect if skip-init is true.<br /> |
| `antsibull-docs-version` |  | The version of antsibull-docs to install. When set, it refers to a git ref from which to install.<br />If not set, the latest version from PyPI is installed.<br /> |
| `antsibull-docs-repository` | <code>ansible-community/antsibull-docs</code> | When antsibull-docs-version is specified, this is the GitHub repository to which antsibull-docs-version refers.<br />Has no effect if antsibull-docs-version is not supplied.<br /> |
| `provide-link-targets` |  | A newline separated list of link targets that should not cause reference errors. A small RST file will be created during the build which contains these labels. |
| `intersphinx-links` |  | A newline separated list of entries to add to the intersphinx_mapping in the generated conf.py.<br />Use the syntax `identifier:https://server/path` to add the identifier `identifier` with URL<br />`https://server/path`.<br /> |
| `squash-hierarchy` | <code>false</code> | If 'true', the collection documentation will be created at top-level and not in a subdirectory `namespace/collection_name/`.<br />This is only possible if 'collections' contains exactly one collection.<br /> |
| `index-rst-source` |  | Copy the provided file to `rst/index.rst` intead of templating a default one.<br /> |
| `project` |  | Sets the `project` value in the Sphinx configuration.<br /> |
| `copyright` |  | Sets the `copyright` value in the Sphinx configuration.<br /> |
| `title` |  | Sets the `title` and `html_short_title` values in the Sphinx configuration.<br />If `html-short-title` is also specified, only `title` will be set to the value<br />specified here.<br /> |
| `html-short-title` |  | Sets the `html_short_title` value in the Sphinx configuration. If not specified,<br />the value of `title` will be used.<br /> |
| `extra-conf` |  | A newline separated list of `key=value` entries that will be added to the generated<br />`conf.py`.<br /> |
| `extra-html-context` |  | A newline separated list of `key=value` entries that will be added to the generated<br />`conf.py` in `html_context`<br /> |
| `extra-html-theme-options` |  | A newline separated list of `key=value` entries that will be added to the generated<br />`conf.py` in `html_theme_options`<br /> |
| `append-conf-py` |  | If provided, this text will be appended to the generated `conf.py` as-is.<br /> |

<hr />

### Outputs
| Name | Description |
| ---- | ----------- |
| `build-script` | The path of the build script to execute. |
| `build-html` | The path of the build's html output directory. |
