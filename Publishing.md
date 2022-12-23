1. Update version in `Cargo.toml` and run `cargo check` to update lockfile
2. `export NEW_NOIS_VERSION="0.6.0-beta.2"`
3. `git add Cargo.toml Cargo.lock && git commit -m "Set version: $NEW_NOIS_VERSION"`
4. Run `git tag "v$NEW_NOIS_VERSION"` and ensure everything looks fine in the git history
5. Publish to crates.io: `cargo publish`
6. `git push && git push --tags`