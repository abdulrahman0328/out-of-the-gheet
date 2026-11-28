# Contributing

Thank you for looking at this project. It is shared in the spirit of benefiting others, and every kind of help counts: trying it, reporting problems, improving text, or writing code.

## Ways to help
- **Try it** with real articles in your language and tell us what felt wrong.
- **Report a bug**: open an issue with browser + version, what you did, what you expected, what happened, and the link or file type if it involved import.
- **Suggest an idea**: describe the problem first, then the idea.
- **Send a pull request**: small and focused is best.

## Run and check
No build step. Open `index.html` in a browser (or `python3 -m http.server`). Add `?selftest` to run the built-in checks and confirm they pass before and after your change.

## Principles
1. **Keep it one file and dependency-free** unless there is a strong reason. Opening the tool should stay easy.
2. **Protect user data.** Never make a change that can overwrite or lose a library silently. Prefer rollback over best-effort writes.
3. **Privacy first.** Any new call to a third-party service must be optional, covered by the *Online helpers* switch, and listed in the README table.
4. **Be honest in the UI and docs.** Do not describe a feature that does not exist.
5. **Keep the look and feel**: calm, rounded, Apple-inspired, right-to-left friendly. Arabic and English must both be checked.
6. **Prefer small, readable code** with clear names over clever shortcuts.

## Pull request checklist
- [ ] `?selftest` passes
- [ ] Tried with an Arabic article and an English article
- [ ] Tried offline (if the change touches storage, import or audio)
- [ ] README/ROADMAP updated if behaviour changed
- [ ] No new external service without a setting and documentation

## Good first areas
Accessibility, tests for `parse()` and highlight re-anchoring, EPUB import, vocabulary list, translation provider abstraction.
