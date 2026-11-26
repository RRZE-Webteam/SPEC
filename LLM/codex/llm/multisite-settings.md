# Multisite, roles, settings, and secrets

Read this file when work affects Multisite, activation, permissions, settings, options, secrets, migrations, caches, cron, uploads, or network/site administration.

- Plugins intended for RRZE CMS offerings MUST be fully WordPress Multisite-capable. Single-Site-only plugins are not admissible.
- Correctly separate network-wide and site-specific settings, permissions, data, uploads, activation, updates, migrations, caches, and scheduled tasks.
- Network-global configuration MUST be editable only in Network Admin by authorized Network Admin or Super Admin users.
- Significant site-level configuration MUST be editable only by authorized Site Admin users.
- Editorial users must receive only the controls and capabilities required for editorial work.
- Enforce permissions server-side with WordPress capabilities. Hiding controls in CSS or JavaScript is not authorization.
- Use site options and network options according to their actual scope.
- Network-wide license keys, API keys, tokens, and comparable secrets MUST be stored and managed only as network options.
- Such secrets MUST NOT be copied into site options, shown in site settings, or editable or revealable by Site Admins.
- For site-wide API keys in RRZE CMS offerings, use the `rrze-settings` plugin as required by the full standard.
