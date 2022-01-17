# `_shared-docs-build-publish-surge.yml`
## Ansible collection docs - publish to Surge

### Jobs
| ID  | Name | Permissions |
| --- | ---- | ----------- |
| `build-ansible-docs` | Publish to Surge.sh | <ul><li><strong>contents</strong>: <code>read</code></li> |

<hr />

### Inputs
| Name (✅required) | Type | Default | Description |
| ----------------- | ---- | ------- | ----------- |
| `artifact-name` | string |  | The build artifact that contains the rendered HTML. Required when action == 'publish' |
| `surge-site-name`✅ | string |  | The full surge site domain to publish or teardown. |
| `action` | string | <code>publish</code> | Action to perform. 'publish' to publish the site, 'teardown' to tear it down. |

<hr />

### Secrets
| Name (✅required) | Description |
| ----------------- | ----------- |
| `SURGE_TOKEN`✅ | The token used for publishing to surge. |

<hr />

### Outputs
| Name | Description |
| ---- | ----------- |
