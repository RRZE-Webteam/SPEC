# Editor UX, administration, and blocks

Read this file when work affects WordPress administration, editor workflows, settings UI, posts, pages, custom post types, blocks, shortcodes, or metaboxes.

## User experience and WordPress integration

- Treat usability for non-technical editors and administrators as a primary functional requirement.
- Use WordPress-native administration patterns, controls, notices, settings pages, and editor concepts when suitable Core equivalents exist.
- Normal settings must be self-explanatory, task-oriented, safe by default, and free of unnecessary technical detail.
- Separate advanced, rare, or risky settings into a clearly labeled `Advanced` / `Erweitert` area.
- Provide clear labels, helpful descriptions, validation, and understandable error messages.
- New content functionality for posts, pages, and custom post types MUST use blocks.
- New content-authoring shortcodes are prohibited. Retain legacy shortcodes only for documented backwards compatibility.
- Avoid new classic metaboxes on block-enabled post types. Introduce one only when no current Block Editor-compatible alternative exists and document the reason.
- Put essential, quick block settings in the Block Toolbar. Put complex or advanced settings in the Settings Sidebar.
- A block's ordinary editorial workflow must be understandable without separate documentation; provide contextual help for non-obvious settings.

## Blocks

- Use the agreed, namespaced block name and the correct institutional category.
- Maintain `block.json` accurately.
- Translate every user-visible block string for `en_US`, `de_DE`, and `de_DE_formal`.
- Preserve existing editorial content during block changes.
- Use the WordPress Block Deprecation API when markup, attributes, serialization, or relevant metadata changes.
- Test blocks in the currently operated WordPress version.
- Normal editor and frontend use MUST create no browser-console errors.
- Scope editor CSS to the owning block.
- Do not rely on avoidable inline styles in frontend block output.
- Prefer dynamic rendering in PHP where appropriate.
- Do not store generated HTML in block attributes when structured attributes or dynamic rendering are suitable.
- The editor representation must meaningfully match the frontend output.
