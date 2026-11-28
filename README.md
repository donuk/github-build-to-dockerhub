# github-build-to-dockerhub

Reusable workflow that builds, smoke-tests and publishes a Docker image to Docker Hub.

```yaml
jobs:
  docker:
    uses: donuk/github-build-to-dockerhub/.github/workflows/docker-publish.yml@<sha>
    with:
      image_name: donuk/myimage
      test_script: |
        myimage --version
    secrets:
      dockerhub_username: ${{ secrets.DOCKERHUB_USERNAME }}
      dockerhub_token: ${{ secrets.DOCKERHUB_TOKEN }}
```

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `image_name` | (required) | Docker Hub repository in `namespace/name` form. |
| `test_script` | empty | Optional shell script run inside the built image before publishing. |
| `sync_readme` | `false` | Set to `true` to copy the repository's `README.md` into the Docker Hub repository overview after publishing. |

If `README.md` is missing, or `image_name` is not `namespace/name`, the overview
sync is skipped with a warning. API failures also warn rather than failing the
image publish.

## Secrets

| Secret | Required | Description |
| --- | --- | --- |
| `dockerhub_username` | yes | Docker Hub username. |
| `dockerhub_token` | yes | Token used to log in and push. |
| `dockerhub_description_token` | no | Token used to update the repository overview. Falls back to `dockerhub_token`. |

Docker Hub only permits overview edits with a personal access token that has
**Repo Read, Write, Delete** scope; push-only tokens are rejected by the API.
Store such a token as `DOCKERHUB_DESCRIPTION_TOKEN` in calling repositories if
the push token should stay narrowly scoped:

```yaml
    secrets:
      dockerhub_username: ${{ secrets.DOCKERHUB_USERNAME }}
      dockerhub_token: ${{ secrets.DOCKERHUB_TOKEN }}
      dockerhub_description_token: ${{ secrets.DOCKERHUB_DESCRIPTION_TOKEN }}
```
