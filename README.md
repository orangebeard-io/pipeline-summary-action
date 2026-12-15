# Orangebeard pipeline summary (GitHub Action)

Shows the Orangebeard test runs of your workflow in the job summary, and in one comment on the pull request that is
updated on every run. It shows runs that were not recorded too, so a missing report is visible.

The step never fails your job because of reporting.

## Usage

Make the Orangebeard client write the run info file, then run this action after the tests. Setting the variable on the
job lets both steps share it:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write   # for the pull request comment
    env:
      ORANGEBEARD_RUN_INFO_FILE: ${{ runner.temp }}/orangebeard-run-info.jsonl
    steps:
      - uses: actions/checkout@v7
      - run: ./run-the-tests.sh          # reports to Orangebeard with a current client
      - uses: orangebeard-io/pipeline-summary-action@v1
        if: always()
        with:
          token: ${{ secrets.ORANGEBEARD_TOKEN }}
```

The token is a personal access token with the `LISTENER` or `DATA` scope, of a member of the project.

## Inputs

| Input | Default | Meaning |
|---|---|---|
| `token` | required | Orangebeard personal access token. |
| `run-info-file` | `$ORANGEBEARD_RUN_INFO_FILE` | The file the clients appended to. |
| `timeout` | `2m` | How long to wait for each run to be processed. |
| `comment` | `true` | Comment on the pull request. |
| `key` | | Gives a second summary step in the same workflow its own comment. |
| `github-token` | `github.token` | Token used to comment. |
| `version` | `latest` | Version of the `orangebeard-pipeline-summary` CLI. Pin it for reproducible builds. |

Pull requests from forks get a read-only token: the job summary is still written, and the comment is skipped with a
warning in the log.

## Development

The action downloads the CLI from <https://github.com/orangebeard-io/pipeline-summary> and checks its checksum.
`scripts/install.sh` is a copy of the installer in that repository.
