default: build

build:
	go build ./...

install:
	go install .

lint:
	@test -z "$$(gofmt -l .)" || (gofmt -l . && echo "gofmt: the files above need formatting" && exit 1)
	go vet ./...

test:
	go test ./... -count=1 -timeout 10m

# Acceptance tests create billed resources on a local or staging API, never
# production; see README.md, "Acceptance tests".
testacc:
	TF_ACC=1 go test ./internal/provider/ -run '^TestAcc' -v -count=1 -timeout 60m

docs:
	go generate ./...

# The release path. .github/workflows/release.yml can build the same draft
# only when RELEASE_FROM_ACTIONS is enabled (it is not); use one path per
# version, never both. GoReleaser is pinned; see README.md, "Releasing".
GORELEASER = go run github.com/goreleaser/goreleaser/v2@v2.20.0

release-check:
	$(GORELEASER) check

release-local:
	@test -n "$(GPG_FINGERPRINT)" || (echo "GPG_FINGERPRINT is not set: use the long id of the RSA key registered on registry.terraform.io" && exit 1)
	@git describe --exact-match --tags --match 'v*' HEAD >/dev/null 2>&1 || (echo "HEAD has no v* tag: tag it once, for example: git tag v0.1.0 && git push origin v0.1.0" && exit 1)
	@test -z "$$(git status --porcelain)" || (echo "the working tree is not clean" && exit 1)
	GITHUB_TOKEN="$$(gh auth token)" GPG_FINGERPRINT="$(GPG_FINGERPRINT)" $(GORELEASER) release --clean

.PHONY: default build install lint test testacc docs release-check release-local
