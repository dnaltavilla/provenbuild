# ProvenBuild

A method for delivering software that is ready to use, so that problems are found during development and not by the user after delivery.

The plugin contains one skill, `software-delivery-quality`. Claude uses it when you start a project, add or change a feature, report a bug, or get ready to build, deliver or publish. It leaves questions, code snippets and throwaway scripts alone.

## What it does

- **Lets risk decide the effort.** A changed label gets a quick look, a change to how data is saved gets a backup and a tested way back.
- **Tests in real conditions.** It works out the systems, screens, amounts of data and settings that the software will really meet, and tests in those.
- **Asks ten questions about every feature.** For example what happens when it is switched off, interrupted halfway, or used by two people together.
- **Fixes bugs at the cause.** It reproduces the bug, looks for the same mistake in the rest of the project, and adds a test. When the same part fails twice, it proposes rethinking that part.
- **Reports honestly.** Every delivery says what was seen working, what was only simulated and what was not tested.

There are further notes on security, data and migrations, platforms, dependencies and testing. Claude reads them only when a change needs them.

## How to use it

Ask for what you need as usual, in any language, for example:

- "Build an app to keep track of our equipment"
- "The export fails when the list is empty"
- "Make the final version for Windows and macOS"

You can ask for fewer checks. The report will then say what was left out.

## Privacy

The plugin is made only of text instructions. It has no scripts, hooks or servers, it collects no data and it sends nothing to other services.

## Limits

It does not promise software without bugs, and it does not replace a review by a person where a mistake would have serious consequences.

## License

MIT
