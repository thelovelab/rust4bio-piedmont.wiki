Will organize this later; for now just a list of things:

* Always use [clippy](https://doc.rust-lang.org/nightly/clippy/)!
* Always run `cargo fmt` before you commit code!
* Use `cargo add` and `cargo remove` to add and remove dependencies.
* Consider using [`cargo-dist`](https://github.com/axodotdev/cargo-dist) to produce binaries of your packages.
* Use [`cargo-edit`](https://crates.io/crates/cargo-edit); it provides the `cargo upgrade` command to automatically bump the versions of your dependencies (in a semver-compatible manner), and to list which dependencies would need a new minor or major version.
* If you are developing a library or application that depends on your own library, and you need to make changes to them together until you are ready to release both, consider using [Cargo's ability to pull from a Git location when building locally](https://doc.rust-lang.org/cargo/reference/specifying-dependencies.html#specifying-dependencies-from-git-repositories).  This allows specifying a repo (and even a branch) that you will pull from when building.  When you push to crates.io, however, the build will pull in the official packaged release (so be sure to push the release of the dependency to crates.io first!).
