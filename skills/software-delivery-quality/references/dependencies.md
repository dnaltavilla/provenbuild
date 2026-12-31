# Dependencies and repeatable builds

## Before adding a library
- Is it really needed, or is what the project already has enough?
- Is it maintained, does its licence allow the distribution, and is it free of charge if the user requires that?
- Does it work on all the supported systems and processors?
- How much does it weigh on size, startup and memory?

Check versions and licences in the official sources, not from memory.

## Checks before distributing
1. **Pinned versions** with the project's own mechanism (a lock file or a list of exact versions), saved together with the code.
2. **Known vulnerabilities:** look them up with the audit tool that belongs to the project's language, or in a public list of vulnerabilities. Consider whether the problem concerns the real use.
3. **Outdated libraries:** list them. Update those with security problems or incompatibilities; the others at a separate time, not close to a delivery.
4. **Compatibility:** no conflicts between versions, full tests after every update.
5. **Clean environment:** build and start the product from scratch, on a machine or in a folder without the developer's components. This finds what is missing from it.
6. **Content of the product:** compare it with the previous version. Differences in size or missing components need an explanation.
7. **Repeatable build:** the written instructions are enough for another person to get the same product.

Adding new tools to the user's computer follows the permissions already given. If a check is not possible, list it among the things not verified.
