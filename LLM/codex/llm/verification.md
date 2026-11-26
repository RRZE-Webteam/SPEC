# Verification before declaring work complete

Read this file before finalizing substantial implementation, review, audit, release, security, Multisite, block, or deployment work.

Verify and report as applicable:

- requested functionality and error paths;
- WordPress Single Site and Multisite behavior;
- capability boundaries;
- site/network option separation;
- secret handling;
- validation, sanitization, escaping, nonces, REST/AJAX authorization, SQL safety, file handling, and external resources;
- accessibility in frontend, admin, and Block Editor;
- translations and user-facing documentation;
- build;
- lint;
- PHP lint;
- PHPCS;
- tests;
- WordPress Plugin Check when tools are available;
- browser-console behavior for blocks;
- synchronized version and compatibility metadata;
- direct executability of `main`.

Do not claim a check ran unless it actually ran.

For audits, use the current `RRZE-WordPress-Plugin-Testprompts.md` and the RRZE WordPress development-environment specifications.

Separate clearly:

- executed tests;
- static review;
- manual review;
- untested items.
