# Data, performance, and compatibility

Read this file when work affects stored data, dates/times, options, migrations, queries, caching, remote calls, cron, lifecycle hooks, error handling, or compatibility.

- Use WordPress timezone-aware APIs for user-visible dates and times.
- Prefer arrays or JSON-compatible structures; do not store PHP object instances in options.
- Make stored-data changes backwards-compatible or provide a migration.
- Avoid unnecessary queries, remote requests, large autoloaded options, duplicated work, and expensive tasks on every frontend request.
- Make cron jobs, activation/deactivation, migrations, updates, cache invalidation, and error handling safe for Multisite and repeatable execution.
- Do not use deprecated WordPress APIs or obsolete patterns when a supported alternative exists.
