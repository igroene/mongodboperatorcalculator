# Contributing

[Back to the README](README.md)

## Verification

Use Go 1.24 or newer. Before opening a pull request, format the code and run the checks:

```bash
gofmt -w src
go test ./...
go vet ./...
go build -o mongodboperatorcalculator ./src
git diff --check
```

Update the documentation when behavior changes. Keep the README focused on getting started; put reference material in the relevant guide under `docs/`.

## Documentation examples

`TestReadmeExamplesMatchOutput` checks the complete request/response pairs in [docs/examples.md](docs/examples.md) against real HTTP handler output, including error status codes. It also scans `README.md` and the other `docs/*.md` files for marked examples.

Each pair uses a unique name within its file, with markers directly before fenced code blocks:

    <!-- request:example-name -->
    ```json
    { ... }
    ```

    <!-- response:example-name status=422 -->
    ```json
    { ... }
    ```

The response status defaults to `200` when omitted. Use `ini` instead of `json` for human-output responses. Keep full responses in `docs/examples.md`; label any shorter excerpts elsewhere as excerpts, without the full-response markers.

After an intentional output change, regenerate the marked responses and review the diff:

```bash
go test ./src -run TestReadmeExamples -update-readme
git diff -- README.md docs
```

The existing `-update-readme` flag is retained for compatibility. It updates marked responses in all scanned documentation files, not just the README. Also review unmarked excerpts and the [operator mapping](docs/operator.md) if their values are affected.

## Releasing

Version numbers follow the rules in [Versioning and public API](docs/go-library.md#versioning-and-public-api). Every release is a tag, and the tag must match the `VERSION` constant in `src/mongodboperatorcalculator/Constants.go`. CI fails a tag push when they differ.

1. Set `VERSION` to the new version, for example `v0.4.0`, in a pull request together with the changes it releases.
2. After the pull request is merged, tag the merge commit and push the tag:

   ```bash
   git switch main
   git pull
   git tag -a v0.4.0 -m v0.4.0
   git push origin v0.4.0
   ```

3. Create a GitHub release from the tag. List changes to the public API and sizing assumptions in the notes, then the other changes:

   ```bash
   gh release create v0.4.0 --verify-tag --generate-notes
   ```

4. Confirm the Go module proxy resolves the version:

   ```bash
   GOPROXY=https://proxy.golang.org go list -m github.com/igroene/mongodboperatorcalculator@v0.4.0
   ```

Never move or delete a published tag. The module proxy caches it, so fix a bad release with a new version.
