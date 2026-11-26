# PHP, JavaScript, CSS, and code structure

Read this file when implementing or reviewing PHP, JavaScript, TypeScript, CSS, SCSS, identifiers, or source/generated files.

- Use WordPress APIs and coding standards unless an RRZE rule explicitly overrides them.
- Keep procedural PHP limited to bootstrap code.
- Organize non-trivial business logic in small classes with clear responsibilities.
- Use namespaces and plugin-specific prefixes to prevent collisions.
- Follow K&R brace style.
- PHP arrow functions SHOULD NOT be used.
- Avoid anonymous PHP functions unless genuinely necessary.
- Modern JavaScript and TypeScript may use arrow functions where idiomatic.
- Prefer TypeScript for complex JavaScript.
- Do not edit generated files manually. Modify source files and regenerate the result.
- Every frontend or backend output controlled by the plugin MUST use a wrapper class based on the plugin slug.
- CSS selectors affecting plugin UI MUST be scoped below that wrapper.
- Do not introduce broad global selectors that can affect WordPress Core, themes, or other plugins.
- Prefix plugin-owned option names, transient names, storage keys, and other global identifiers with the plugin slug.
