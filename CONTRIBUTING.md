# Contributing guide

Thank you for your interest in and support for this project! 🎉

You are welcome to take part in the project by filing Issues, opening Pull Requests, fixing bugs, improving the documentation, or proposing new features.

Before you start contributing, please read the notes below so we can collaborate efficiently.

---

## 1. Ways to contribute

You can take part in the project in the following ways:

* Report bugs
* Propose new features
* Fix existing problems
* Improve the code structure or performance
* Improve the UI / UX
* Improve the project documentation
* Add comments
* Improve compatibility
* Submit new feature implementations

---

## 2. Filing an Issue

If you find a bug or have a suggestion for a new feature, please create an Issue first.

When filing a bug, try to include the following information:

* Problem description
* Version where the problem occurs
* Android / system version
* Device model
* Steps to reproduce
* Expected behaviour
* Actual behaviour
* Error logs
* Screenshots or screen recordings (if any)

For example:

```text
Problem:
After entering the game library page, pulling up does not load the next page.

Steps to reproduce:
1. Open the app
2. Enter the game library
3. Scroll to the bottom
4. Keep pulling up

Expected behaviour:
The next page of games loads.

Actual behaviour:
No loading is triggered.

Device:
Android 15
```

For feature suggestions, try to explain:

```text
Feature:
I would like a game favourites feature.

Purpose:
So users can quickly find the games they play often.

Suggested implementation:
Add a favourite button to the game card, and add a "Favourites" category.
```

---

## 3. Fork the project

First, Fork this project to your own GitHub account.

Then clone your repository:

```bash
git clone https://github.com/YOUR_USERNAME/PROJECT_NAME.git
```

Enter the project directory:

```bash
cd PROJECT_NAME
```

Add the original repository as an upstream repository:

```bash
git remote add upstream https://github.com/ORIGINAL_OWNER/PROJECT_NAME.git
```

List the remote repositories:

```bash
git remote -v
```

---

## 4. Code conventions

When submitting code, try to stay consistent with the project's existing code style.

Basic requirements:
* Vibe coding must strictly follow the code conventions in `AGENTS.md`.
* Use the repository Gradle Wrapper and the pinned toolchain; the Kotlin version follows `gradle/libs.versions.toml`, and the environment and verification commands are in [AGENTS.md](AGENTS.md#build)
* Use clear, meaningful variable names
* Avoid meaningless abbreviations
* Avoid duplicated code
* Do not submit obviously unrelated code changes
* Do not reformat the whole project at will
* Delete unused code and debug code
* Do not submit sensitive information
* Add comments where appropriate for complex logic

---

## 5. Commit conventions

Try to keep each Commit limited to one kind of change.

The following format is recommended:

```text
type: short description
```

For example:

```text
feat: add a game favourites feature
fix: fix the game library not loading on pull up
refactor: rework the game scanning logic
docs: update the README
style: improve the game card layout
perf: improve game list loading performance
chore: update project dependencies
```

---

## 6. Submitting code

After finishing your changes:

```bash
git add .
```

Commit:

```bash
git commit -m "feat: add a game favourites feature"
```

Push to your own repository:

```bash
git push origin feature/game-favorite
```

Then create a Pull Request on GitHub.

---

## 7. Pull Request conventions

When creating a Pull Request, try to provide a clear description.

Recommended format:

```markdown
## What changed

A short description of what this PR does.

## Why the change

Why this change is needed.

## Main changes

- Changed xxx
- Added xxx
- Fixed xxx

## Testing

- [x] Local testing done
- [x] Existing features work
- [ ] Tested on multiple devices

## Related Issue

Closes #123

## Screenshots

If the change touches the UI, attach before and after screenshots.
```

A single PR that mixes many unrelated features and changes is not accepted; it is hard to review and unclear.
For large amounts of code, create an Issue for discussion first. Make sure the feature fits the project's direction.
If the feature fits the project's direction, then create the PR.

---

## 8. Feature changes and additions

If a Pull Request involves feature changes or additions, please provide:

* A before and after comparison report / a detailed description of the new feature
* A detailed rationale and description of the change / a detailed description of the new feature
* The scope of the solved or added feature and how the problem is solved
* Visual on-device test screenshots and comparisons; if images cannot show it accurately, attach a video link

Please make sure the changes and additions do not break the integrity and accuracy of other features.

---

## 9. UI changes

If a Pull Request involves interface changes, please provide:

* Before screenshots
* After screenshots
* Phone interface screenshots
* Tablet interface screenshots (if applicable)
* Landscape screenshots (if applicable)
* Dark mode screenshots (if applicable)

Please make sure the change does not break the layout at other screen sizes and conforms to the UI guidelines.

---

## 10. Engine and low-level changes

If a Pull Request involves engine or low-level changes, please provide:

* A detailed report comparing the actual optimisation effect with the expectation
* A link to an on-device test video or intuitive screenshots
* A detailed rationale and description of the change
* Small-scale real-world usage testing
* Where false positives are possible, mark the relevant code sections and explain them


Please make sure the change does not break the normal and complete operation of the engine and low-level layers.

---

## 11. Bug fixes

When fixing a bug, try to explain:

```text
Cause:
xxx

Fix:
xxx

Impact:
xxx

Test result:
xxx
```

If a corresponding Issue exists, you can write in the Pull Request:

```text
Fixes #123
```

Or:

```text
Closes #123
```

After the Pull Request is merged, the corresponding Issue closes automatically.

---

## 12. New features

For larger new features, create an Issue for discussion first.

This lets us confirm in advance:

* Whether the feature fits the project's direction
* Whether someone has already implemented it
* Whether a more suitable implementation exists
* Whether the architecture needs adjustment
* Whether it will affect existing features

This avoids finishing a large amount of development only to find the feature cannot be merged.

---

## 13. Pull Request review

After submitting the PR, wait for the bot to make suggestions and revise accordingly.
If you disagree, reply separately to explain each specific false positive in the bot's review.
Do not explain several problems in one reply; answer each problem separately.

For example:

* Change the code structure
* Adjust naming
* Fix compatibility issues
* Add exception handling
* Supplement the documentation
* Fix UI issues

You can keep committing to the original branch.

The Pull Request updates automatically; there is no need to create a new PR.

---

## 14. Merge requirements

Before merging, a Pull Request should meet:

* The project compiles normally
* There are no obvious runtime errors
* Existing features are not broken
* No sensitive information is committed
* No large number of unrelated file changes
* The Commit messages are basically clear
* The new code matches the project's overall style
* UI changes have no obvious adaptation problems

The final decision on merging is made by the project maintainers based on the actual situation.

---

## 15. Code of conduct

Please stay friendly and respectful in project discussions.

Please avoid:

* Personal attacks
* Malicious mockery
* Pointless arguments
* Spam
* Posting content unrelated to the project
* Malicious Issues or Pull Requests

It is normal to have different technical opinions; please keep the discussion focused on the code and the problem itself.

---

## 16. First time contributing to open source?

If this is your first Pull Request, that is perfectly fine.

The basic flow is actually simple:

```text
Fork the project
   ↓
Clone locally
   ↓
Create a new branch
   ↓
Change the code
   ↓
Commit
   ↓
Push
   ↓
Create a Pull Request
```

If your implementation still has gaps, you can submit the PR first and keep revising it based on review comments.

---

## Thanks for contributing ❤️

Thanks to every contributor who has taken part in development, testing, feedback and documentation maintenance for this project.

Every Issue, Pull Request and suggestion helps the project get better.

You are welcome to contribute!
