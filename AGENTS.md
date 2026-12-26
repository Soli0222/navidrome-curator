# Repository Notes

- This Go service curates a Navidrome library and embeds its plain JavaScript UI from `web/`. See `README.md` for deployment and `SPEC.md` for behavior.
- From the repository root, use the Go version in `go.mod` and golangci-lint v2.16.0. Run `go mod tidy -diff`, `golangci-lint run`, and `go test -race -coverprofile=coverage.out ./...`.
- Build with `CGO_ENABLED=0 go build -o navidrome-curator ./cmd/navidrome-curator`. If changing JavaScript, run `for f in web/static/*.js; do node --check "$f" || exit; done`; CI also checks translation key parity.
- For QA without credentials, `go test ./internal/server ./internal/notify` uses temporary libraries and loopback HTTP fixtures. Do not point tests at a real Navidrome library or webhook.
- Optionally run `lefthook install` to enable the pre-commit check.
