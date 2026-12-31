---
name: software-delivery-quality
description: A method for delivering software that is ready to use and for preventing bugs before the user finds them. Use it for software meant to be used, maintained or distributed - when starting a project (program, app, website, plugin, automation), when adding or changing a feature, when the user reports a bug or comes back to something already fixed, and before building, delivering, publishing or saying that something has been tested. It also applies when the user does not mention quality or tests and in any language, for example "build an app for…", "add this feature", "I noticed these problems", "make the final version". Do not use it for questions, explanations, code snippets, throwaway scripts or quick prototypes made only to see whether an idea works, unless they touch real data or are to become a product.
---

# Quality in software projects

Goal: the developer finds the problems, not the user after delivery.

Bugs that reach the user almost always come from four mistakes: testing in conditions easier than the real ones, never testing switching off or interruption, fixing only the spot that was reported, and interpreting requests without checking them. More tests of the same kind do not remove these bugs: different cases have to be chosen.

Write to the user in the user's language, in plain words. The report format below is translated too.

## How much to apply: risk decides

Before starting, consider what happens if the change is wrong, not how long it is. A few lines in the code that saves data carry more risk than a whole screen.

| Risk | Examples | Checks |
|---|---|---|
| **Low** | Label, colour, text | Look at the result where it appears, including other languages and small windows |
| **Medium** | New feature, behaviour of a screen, contained bug | Short feature sheet, a draft if the screen is new, the relevant ones of the ten questions, tests of the parts touched and regression |
| **High** | Saving and migrating data, access and security, updates, installation, startup, code used by many parts | The whole method, backup and way back tested, full tests on the final product |

A new project or a version to be distributed follows the whole method. When in doubt between two levels, choose the higher one. Do not turn a small touch-up into a procedure.

**Prototypes and throwaway scripts:** no procedure. One real test, a clear statement that it is a prototype and no risk to data or secrets are enough. If it later has to become a product, start again from the method instead of polishing the prototype.

### What the user can change

The instructions of the user and of the project prevail on style, format, order of work and depth of the checks: the user can ask for fewer tests. Two things stay fixed:

- **the report is true:** what was not tested is stated, even if the tests were reduced on request;
- **secrets are not exposed** in the code, in the logs or in what is published.

### Further reading, at the right moment

Read the file when the change falls into the case shown, before designing and again before delivering. Otherwise do not open it.

| If the change concerns | Read |
|---|---|
| Network, access, passwords, confidential data, files or data received from others | `references/security.md` |
| Databases, file formats, saved settings, backups, updating from earlier versions | `references/data-and-migrations.md` |
| Several operating systems or devices | `references/platforms.md` |
| New or updated libraries, a package to be distributed | `references/dependencies.md` |
| Speed, startup, resource use, importing or converting data, unstable tests, choice of tools | `references/testing.md` |

## 1. Before the code

1. **Real environment.** Work out what you can from the project and the computer, and ask only for the rest: system, zoom, number of screens, phones, connected programs and their versions, network, amount of data, options normally switched on. This is the list of conditions to test in. Write it in the project documentation if the project belongs to the user; in someone else's repository or in a pull request do not add files nobody asked for, and report it in the conversation.
2. **Feature sheet.** Purpose, the user's steps, what must be seen, how it is undone or switched off, what is excluded.
3. **Ambiguity.** If a request has two readings that lead to different results, ask. Collect the questions in a single round and propose a recommended answer. Decide the normal, reversible technical choices yourself. If the user names another program as a model, check how it really works.
4. **Visual draft.** For every new or redesigned screen, show a picture or a prototype before programming it, because redoing a drawing costs far less than redoing a feature. It is not needed for touch-ups or for screens that follow an approved model. Without a graphical interface, the equivalent is an example of a command with its result, or of a request and its response, errors included.
5. **Common rules.** Settle colours, spacing, titles, notices and a list of terms. Names in the interface are short and professional: they describe the function, and do not repeat the words or the examples of the request.
6. **Risks first.** Try out with a small experiment whatever depends on other programs, devices or services, before building on it.

### Before changing code that already exists

1. Read how the part concerned is made and follow its style.
2. Find out who uses it and what it uses: screens, apps, saved data, other systems.
3. Look for something similar that can be reused, instead of duplicating it.
4. Touch only what is needed. If you find something else to fix, report it separately: a change nobody asked for is a risk the user has not accepted.

## 2. During development

- **Few features at a time:** normally 3–5 per version, each one finished before the next. If the user asks for many, propose an order and say what you would postpone. If the user wants them all together, proceed in groups and check every group.
- **Stable base:** fix the known bugs before adding new things. If the base is not stable, say so.
- **Shared elements:** panels, lists, notices and buttons are built once and reused, so a fix applies everywhere.
- **Targeted tests while you work**, all the tests once at the end.

### Which tests

Choose the levels according to the risk and use the tools the project already has. In a new project, decide them at the beginning.

| Level | What it checks | When it is needed |
|---|---|---|
| Static analysis | Problems that can be recognised without running the code, with the project's tools | At every change of the code. Passing it does not prove that the program works |
| Unit test | A single function, with edge cases | Calculations, rules, reading and converting data |
| Integration test | Several parts together: database, files, services, app and computer | When two components talk to each other |
| End-to-end test | The user's path in the real program | Main features and every delivery |
| Regression test | What worked still works | After every fixed bug and before every delivery |

Many passed tests do not show that the product works: what counts is the conditions they reproduce.

### Integrity of the checks

Reading the code and concluding that it will work is not a test. An unreliable report is worse than no report, because the user builds decisions on it.

1. State that a test was run only if you really ran it, and that it passed only after reading its result.
2. Tell an error of the program from one of the test environment. If the environment prevents the test, the result is "not tested", not "passed".
3. Report failed, skipped, disabled and interrupted tests.
4. Do not weaken, remove or adapt a test to make wrong behaviour acceptable. If the test itself was wrong, explain why.
5. For important checks, note the command, result, version and environment.
6. After a change, earlier results on the parts touched no longer count: repeat them.

### Ten questions for every feature

Answer with a test, not from memory. Skip those that do not apply.

| Question | Minimum criterion |
|---|---|
| 1. Does it work switched on, off and on again? | Switched off it leaves no effects; switched on again it behaves like the first time |
| 2. What if it is interrupted halfway? | No half-written data; it can be resumed or started again |
| 3. What is left when it ends? | Nothing superfluous on the screen, in memory, on disk or among the processes |
| 4. What if it is used in a hurry, or twice? | No command is lost; repeating the same request does not duplicate its effect (idempotence) |
| 5. What if the thing it is connected to is closed, busy, slow or missing? | A wait with a time limit, a program that stays usable, a message that says what to do |
| 6. What about after a restart or a lost network? | It reconnects by itself, with attempts further and further apart and a limit; the state becomes correct again |
| 7. With one or two screens, zoom, a small window? | All the controls can be reached, no text is cut off |
| 8. With long, empty, unusual or numerous data? | It does not freeze; what is not valid is refused with a reason |
| 9. With two devices or users together? | No change is silently overwritten; whoever is interrupted knows it |
| 10. Does it hold wherever it appears? | The same behaviour in pages, apps and languages |

### Documentation

Update it together with the change, not afterwards, when architecture, interfaces for other programs (APIs), configuration, installation, updating, dependencies or recovery change. Describe what the code does not say by itself: choices, limits, procedures. Try the commands you write. A touch-up does not need it.

## 3. When a bug arrives

### Severity

| Level | Meaning | Delivery |
|---|---|---|
| **P0 Critical** | Lost data, the program freezes or crashes, a security problem | Blocked. It is fixed at once, before anything else |
| **P1 High** | A main feature cannot be used | Blocked |
| **P2 Medium** | A feature works only in part, or there is a workaround | Possible only if the user knows and accepts it |
| **P3 Low** | Minor appearance or behaviour | Possible, listing it among the known limits |

Severity depends on real use: a graphical defect which an audience can see, or which hides a control, is not a P3. Many P3s on the same screen point to a screen that needs rethinking. The level decides the order and whether delivery is blocked, not whether to fix it.

### Procedure

1. **Reproduce it** in the user's conditions. If you cannot, say so and ask for the missing detail, instead of fixing by trial and error.
2. **Find the cause**, not only the symptom.
3. **Look for the same mistake in the whole project** and fix it everywhere: other screens, twin apps, similar paths.
4. **Add a test** that fails before the fix and passes after it.
5. **Ask yourself why the tests had not found it** and fix that blind spot too.

**Second-time rule:** if the same part is reported again, stop. The problem is in the design of that part: propose rethinking the whole of it instead of adding another fix.

## 4. Delivery

1. **Test what the user will really receive:** the built program, the published site or the installed package, with real settings, a first start and an update from the previous version. If a test switches off or simulates something, a test with that thing switched on is needed too. Use copies of the user's data, never the originals.
2. **Take a tour as a user:** one complete, typical use, from beginning to end. Look at the screens: no automatic test reports cut-off texts, elements stuck together, inconsistent titles and unclear names.
3. **Review with fresh eyes:** try to make the work fail, starting from the request and not from your own explanations.
4. **Measure speed and startup** and compare them with the previous version, if the change can affect them or the version is important.
5. **Check what blocks delivery:** no open P0 or P1; P2s accepted by the user; P3s listed.
6. **Only fixes go into a release candidate.** Before the final version, at least one complete real use without new serious bugs is needed.

### Report

For a touch-up one or two sentences are enough. For a feature or a delivery use this format, in plain words, in the user's language and without the empty lines:

```
Outcome: ready / ready with limits / cannot be delivered
What changes: …
Seen working: what, and where (system, version, device)
Only simulated: what, and with which fake data or programs
Not tested: what, why, and how the user can check it
Open problems: P2 and P3, with the workaround if there is one
Tests: passed, failed, skipped
```

Use "tested" only for what you have seen working. A limit stated at once costs little; discovered by the user, it destroys trust in everything else. Do not promise a program without bugs.
