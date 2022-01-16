# `ansible-docs-build-init`
## Initialize the environment for building Ansible docs

Sets up various requirements and preparation for building Ansible docs. Requires Python.

### Inputs
| Name (✅required) | Default | Description |
| ----------------- | ------- | ----------- |
| `dest-dir` | <code>${{ runner.temp }}/docsbuild</code> | The destination directory for preparing the build environment. Note that this must be within the Workspace for hashes to be calculated. |
| `collections` |  | Limit the docs build to one or more collections, in the form namespace.collection.<br />Multiple collections should be separated by spaces.<br />If this isn't limited, then all collections in the collections path will be included in the built docs.<br /> |
| `skip-init` | <code>false</code> | If 'true', dest-dir will be assumed to already be initialized, so this action will only install<br />antsibull and the contents of the requirements.txt file in dest-dir.<br /> |

<hr />

### Outputs
| Name | Description |
| ---- | ----------- |
| `build-script` | The path of the build script to execute. |
| `build-html` | The path of the build's html output directory. |
