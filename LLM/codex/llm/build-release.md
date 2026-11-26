# Repository, metadata, build, and deployment

Read this file when work affects repository structure, metadata, versions, compatibility declarations, dependencies, build tooling, generated assets, Git, CI, packaging, deployment, or releases.

- Every plugin MUST be maintained in Git, with GitHub or GitLab as its canonical repository.
- `package.json` is the canonical source for version, compatibility, repository, and author metadata.
- It MUST contain structured repository information, structured responsible author information, and compatibility values for required WordPress, tested WordPress, and required PHP versions.
- A Node.js metadata synchronization script MUST propagate version and compatibility values to plugin headers, `readme.txt`, and every other required location.
- Do not maintain the same version or compatibility value manually in several files.
- Use `@wordpress/scripts` (`wp-scripts`) as the default build tool for WordPress and Block Editor behavior.
- A project that only generates assets, readme content, or version metadata and does not build WordPress blocks may use a focused `esbuild` and `sass` script instead.
- In mixed projects, use `wp-scripts` for WordPress and block-specific build tasks and separate scripts for metadata or asset-only tasks where justified.
- If Node dependencies are used, commit `package-lock.json` for reproducible development, CI, and release builds.
- Use `.gitignore` for local, temporary, IDE, credential, and non-project artifacts.
- Never use `.gitignore` to omit runtime files required in production.
- Do not commit secrets.
- `main` is the deployable artifact.
- `main` MUST contain a directly executable plugin, runtime dependencies, and generated production assets.
- The production server must not require an additional build.
- Deploy from `main` through the Git updater.
- Do not use manual ZIP upload or ZIP exchange as the standard release process.
- Production CSS and JavaScript must be minified and free of source maps.
- Development assets may be unminified with source maps.
