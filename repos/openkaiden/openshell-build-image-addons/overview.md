# openkaiden/openshell-build-image-addons

This repository builds OCI addon images for OpenShell Build Image. Each addon lives under `addons/<category>/<addon>/` and publishes one OCI index for `linux/amd64` and `linux/arm64`. Addons with libc-specific payloads publish separate glibc and musl variants.

- `addon.yaml` supplies catalog metadata and the release version passed to the installer as `ADDON_VERSION`. `build.yaml` describes the build and refers to shared builder images and tools under `catalog/`. [Addon conventions](https://github.com/openkaiden/openshell-build-image-addons/blob/main/CONVENTIONS.md)
- CI builds the checked-in Containerfiles with the repository root as the build context. When a recipe or catalog change affects rendered output, regenerate and review the affected Containerfiles. Use `--addon <category>/<addon>` to regenerate one addon's variants. [Containerfile generation](https://github.com/openkaiden/openshell-build-image-addons/blob/main/CONVENTIONS.md#addon-build-conventions)
- CI applies each addon variant to compatible base images, checks the payload against `inventory.yaml`, and runs the addon's `test.sh` with `/bin/sh` and networking disabled. Refresh the inventory when an intentional payload change affects its paths or symlink targets. [Image verification](https://github.com/openkaiden/openshell-build-image-addons/blob/main/.github/IMAGE-BUILDS.md#verify-an-addon)

Run these commands from the repository root to check the Rust generator and regenerate Containerfiles.

```sh
cargo test --locked --manifest-path tools/containerfile-gen/Cargo.toml
cargo run --locked --manifest-path tools/containerfile-gen/Cargo.toml -- --output-dir .
git diff -- 'addons/*/*/Containerfile*'
```

Run `bats .github/tests` for the CI shell scripts. The verifier tests use stubbed container tooling and expect Linux, Bash 4.4 or later, `jq`, `yq` v4, and GNU filesystem utilities. [Script tests workflow](https://github.com/openkaiden/openshell-build-image-addons/blob/main/.github/workflows/script-tests.yaml)
