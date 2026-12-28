# AGENTS.md

## About this repo

<!-- Owned by people. Agents propose changes by pull request (factory-knowledge skill). Written from main @ 896d410 and its code graph. -->

- **Purpose:** a PHP gRPC client library for the Citius API (`caas.crypto.v1`), Composer package `citius/citius-php` (`composer.json:2`). It ships generated stubs for three services (`CryptoService`, `KeyManagementService`, `CryptoPolicyService`), connections configured from the Go SDK's YAML schema (TLS, mutual TLS, bearer tokens), and crypto policy evaluation, local from a file or remote through a Citius server.
- **Layout:**
  - `src/` - hand-written client code, autoloaded as `Citius\Client\` (`composer.json:21`): `Config/` (YAML schema), `Dial/` (`Connector`, timeouts), `Auth/` (token providers and `AuthInterceptor`), `Policy/` (`LocalPolicyService`, `RemotePolicyAdapter`, `PolicyServiceFactory`), `Common/` (`Scope`), `Exception/`.
  - `gen/Citius/Grpc/` - generated code, committed, autoloaded as `Citius\Grpc\` (`composer.json:22`).
  - `proto/api/` - git submodule with the `.proto` sources; `buf.gen.php.yaml` - the generation template.
  - `tests/Unit/`, `tests/Integration/`, `tests/Support/` (stub servers, test PKI), `tests/fixtures/` (config and policy files).
- **Build and test:** No CI workflow (there is no `.github/`) and no Makefile. Needs PHP >= 8.3 with `ext-openssl` (`composer.json:6-7`); `ext-grpc` only to call a server (`composer.json:16`). `composer install`, then `composer test` (unit suite) and `composer test:integration` (`composer.json:32-33`). Integration tests whose server is missing are skipped (`README.md:289`): `ReferenceImplementationTest` needs `CITIUS_ADDR` and a running citius-server (`tests/Integration/ReferenceImplementationTest.php:30`), `GoMtlsExampleTest` the Go SDK `examples/mtls` server. Regenerate with `composer run generate` (`composer.json:31`), which needs buf and network access to buf.build.
- **Uses / used by:** uses the agile-crypto/api protos through the `proto/api` submodule, not citius-api-go or citius-api-python; mirrors the citius-go-sdk YAML configuration and `dial.Connect` (`README.md:6`, `README.md:102`). Calls citius-server over gRPC. No agile-crypto repo depends on it.
- **Pitfalls:**
  - Never edit `gen/`: `clean: true` in `buf.gen.php.yaml:2` deletes it on every generation. Commit the submodule pointer and `gen/` together (`README.md:75`).
  - The submodule points at `git@github.ibm.com:citius/api.git` on branch `dev/policy-content-listing` (`.gitmodules:3-4`), not agile-crypto/api `main`, although the README says it tracks `main` (`README.md:23`). The pinned commit `f5bc24e` is not in agile-crypto/api, so a clone without github.ibm.com access cannot init it or regenerate.
  - The generator plugin and the runtime move together: `protocolbuffers/php:v33.2` matches `google/protobuf` ^4.33 (`buf.gen.php.yaml:32`, `composer.json:8`).
  - `buf.validate.*` and `google.api.http` options are stripped at generation (`buf.gen.php.yaml:35`); the client sees no validation rules.
  - `min_version: "1.3"` is rejected with `ConfigException`: the PHP gRPC extension cannot set the TLS version, unlike the Go SDK (`README.md:169-173`, `src/Config/TlsConfig.php:15`).
- **Ask the graph:**
  - `graphify query "how does Connector connect with TLS and token" --budget 1500`
  - `graphify explain "LocalPolicyService"`
  - The graph is mostly generated classes (`AlgorithmDetails` is the top hub); start from `src/` symbols.
  - `graphify-out/` is not in `.gitignore`; never commit it.
