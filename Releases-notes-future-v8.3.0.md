* [ADD] unused-logger: Enable unused-logger check with autofix
  - Enables the hook to detect and automatically fix unused _logger variables.  ￼
* [ADD] xml-template-prettier-incompatible, xml-id-position-first
  - Adds specific XML checks related to Prettier incompatibilities
* [ADD] xml-id-position-first: Ensure the id is the first attribute
* [FIX] pre-commit-config-autofix: Fix prettier to autofix xml
  - Fixes rules so Prettier can properly autofix XML files.  ￼
* [ADD] xml-field-bool-without-eval, xml-field-number-without-eval
  - Checks that detect boolean or numeric XML fields without the eval attribute
