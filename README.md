# Repotell action

Repotell runs in your own CI, reads your repository there, and opens a pull request when the README is out of date.

**Not released yet.** This is a test version. It can change or stop working at any time.

## Use it

The Repotell website creates the workflow file, the settings file and the license key for you. The step that runs Repotell looks like this:

```yaml
- uses: sandeepguptax2003/repotell-action@dev
  env:
    REPOTELL_LICENSE_KEY: ${{ secrets.REPOTELL_LICENSE_KEY }}
```

The job needs `contents: write` and `pull-requests: write`, and a checkout with `fetch-depth: 0`.

## See what would be sent

By default, your source code stays on the runner. Repotell sends a summary, such as file paths and the names of functions and routes.

If you turn on the `send_files` beta, it also sends parts of your source files, docs and setup files, up to 60 KB for each README. Up to 14 KB of that is lines from other code files that match the new text. They are chosen during a real run, and its log lists where they came from.

This prints the summary, and the selected files if the beta is on, with the network turned off:

```sh
docker run --rm --network none -v "$PWD:/repo:ro" ghcr.io/sandeepguptax2003/repotell:dev run --dry-run
```

## License

The engine is closed source. You may use it under the terms in [LICENSE](LICENSE). The licenses of the software inside the image are in `/usr/local/lib/repotell/THIRD-PARTY.txt`.
