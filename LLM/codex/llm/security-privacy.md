# Security and privacy

Read this file for authentication, authorization, forms, requests, REST, AJAX, SQL, files, uploads, remote resources, external services, logging, cookies, storage, or privacy.

Apply everywhere:

**Never trust input, never assume authorization, and escape output at the point of output.**

- Validate expected types, formats, structures, IDs, URLs, files, and request parameters.
- Sanitize incoming values before storage or processing.
- Escape for the actual output context, late at output time.
- Do not pre-escape values for storage without a documented reason.
- Every state-changing browser request needs both an appropriate nonce and a server-side capability check.
- A nonce is not authorization.
- Use prepared SQL for variable values.
- Prefer WordPress APIs over raw SQL where sufficient.
- REST endpoints MUST validate parameters and provide an appropriate `permission_callback`.
- AJAX actions MUST use nonce and capability checks and return structured responses.
- Do not expose secrets.
- Do not trust arbitrary file names, MIME types, URLs, IDs, HTML, or remote responses.
- Do not deserialize untrusted data.
- Avoid dynamic code execution, arbitrary includes, and shell execution.
- Use WordPress HTTP APIs for remote requests.
- Define timeout, failure behavior, authorization, data transfer, and privacy implications for remote requests.
- For automated retrieval of external websites, feeds, APIs, files, or other web resources on behalf of an FAU organizational unit, project, or service, set the HTTP `User-Agent` according to `RRZE-Crawler-Rules.md`; do not rely on library defaults.
- Do not load external services, tracking, cookies, or browser storage without a documented need and all required consent.
- Store plugin logs only below `wp-content/log/`, using the plugin slug in the file or directory name.
- Store plugin uploads through `wp_upload_dir()` below a plugin-slug subdirectory.
- Do not hard-code upload paths.
- Do not execute uploaded files.
