# Technology

## Language and dependencies

- Implement the service in Go, preferring the standard library for HTTP handling and keeping dependencies minimal.
- Always avoid CGO. Build and test with `CGO_ENABLED=0`; dependencies must support pure-Go builds.
- Target Forgejo exclusively and use its native JWT-based Authorized Integrations. Do not introduce a multi-provider Git hosting abstraction.
- Confirm supported Forgejo versions and the integration permission semantics during implementation planning.

## Packaging, distribution, and deployment

- Package the service as a container image and deploy it with Docker Compose on a user-managed server.
- The image registry and supported CPU architectures are undecided.
- Persist any service data in a data directory mounted as a persistent volume.

## Persistence

- If only minimal persistent state is needed, use JSON files in the data directory.
- Do not prefer SQLite. More substantial storage requirements need a separate technology decision.

## Development and quality

- Use Go modules and standard Go tooling.
- Apply Go formatting, run `go vet` and unit tests, and exercise integration behavior against Forgejo in GitHub Actions.
- Keep builds and tests independent of CGO. Omit Go's race detector because it requires CGO.

## Rationale and constraints

- Go and minimal dependencies support a lightweight, self-hosted service.
- Docker Compose is the selected deployment model; no Kubernetes infrastructure is required.
- Forgejo-native integration avoids a provider abstraction layer and supports the project's temporary, narrowly scoped access model.
- Treat the broker as a security boundary: access decisions must reflect agent identity, role, and assigned work. Detailed authorization and credential lifecycle design belongs in implementation planning.
