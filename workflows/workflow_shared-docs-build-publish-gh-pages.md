# `_shared-docs-build-publish-gh-pages.yml`
## Ansible collection docs - publish to GitHub Pages

### Jobs
| ID  | Name | Permissions |
| --- | ---- | ----------- |
| `publish-gh-pages` | Publish to GitHub Pages | <ul><li><strong>contents</strong>: <code>write</code></li><li><strong>pages</strong>: <code>write</code></li><li><strong>id-token</strong>: <code>write</code></li> |

<hr />

### Inputs
| Name (✅required) | Type | Default | Description |
| ----------------- | ---- | ------- | ----------- |
| `artifact-name` | string |  | The build artifact that contains the rendered HTML. Required when action == 'publish' |
| `destination-dir` | string |  | The destination path within the published site. Should not start with a forward slash '/'.<br />If not given, the destination will be calculated based on what triggered the event:<br />- pull - pr/<pr #><br />- push (branch) - branch/<branch name><br />- push (tag) - tag/<tag name><br /> |
| `action` | string | <code>publish</code> | Action to perform. 'publish' to publish the site, 'teardown' to tear it down. |
| `base-url` | string | <code>https://${{ github.repository_owner }}.github.io/${{ github.event.repository.name }}</code> | The base URL of the published site. Do not include a trailing forward slash '/'.<br />This is not used for the publishing process, but the resulting destination dir will be concatenated to it,<br />and then returned in the workflow's outputs.<br /> |
| `publish-gh-pages-branch` | boolean | <code>False</code> | Whether to publish the `gh-pages` branch to GitHub Pages.<br /> |

<hr />

### Secrets
| Name (✅required) | Description |
| ----------------- | ----------- |
| `GH_TOKEN`✅ | The token used for publishing to GitHub Pages.<br />Even when using the workflow token (secrets.GITHUB_TOKEN), it must be passed explicitly.<br /> |

<hr />

### Outputs
| Name | Description |
| ---- | ----------- |
| `url` | The destination path pre-pended with the base-url. |
