# CLAUDE.md — Build Your Own X

## Repository Overview

**Build Your Own X** is a curated, community-maintained index of step-by-step tutorials for re-implementing well-known technologies from scratch. It is a documentation-only repository — there is no runnable application, no build system, and no test suite. The entire content lives in `README.md`.

Maintained by [CodeCrafters, Inc.](https://codecrafters.io). Licensed CC0 (public domain).

---

## Repository Structure

```
build-your-own-x/
├── README.md            # All tutorial content — the sole deliverable
├── ISSUE_TEMPLATE.md    # GitHub issue template for new submissions
├── CLAUDE.md            # This file
├── codecrafters-banner.png
└── .gitattributes       # Marks *.md as linguist-detectable, not documentation
```

There are **no subdirectories**, no source code, no package files, and no CI/CD pipelines.

---

## README.md Structure

The README has three sections:

1. **Header** — banner image and tagline
2. **Table of Contents** — anchor links to each category section
3. **Tutorials** — the main body, organized into category sections

### Category sections

Each category follows this exact pattern:

```markdown
#### Build your own `Category Name`

* [**Language**: _Tutorial Title_](URL)
* [**Language**: _Tutorial Title_](URL) [video]
* [**Language**: _Tutorial Title_](URL) [pdf]
```

- The heading uses `####` (h4) with backtick-wrapped category name.
- Each entry is a bullet (`*`) with bold language tag, italic title, and a bare URL in parentheses.
- Optional type tags `[video]` and `[pdf]` follow the link, space-separated, lowercase, in brackets.
- Language labels use title case (e.g., `Node.js`, `C++`, `C#`, `TypeScript`).
- Multi-language entries list languages with ` / ` separator: `**C# / TypeScript / JavaScript**`.
- Language-agnostic entries use `**(any)**`.

### Table of Contents

Every category section must have a corresponding anchor link in the ToC at the top of the file. The anchor format follows GitHub Markdown auto-id rules (lowercase, spaces to hyphens, special chars dropped).

Example:
```markdown
* [Blockchain / Cryptocurrency](#build-your-own-blockchain--cryptocurrency)
```

---

## Current Categories (in README order)

1. 3D Renderer
2. Augmented Reality
3. BitTorrent Client
4. Blockchain / Cryptocurrency
5. Bot
6. Command-Line Tool
7. Database
8. Docker
9. Emulator / Virtual Machine
10. Front-end Framework / Library
11. Game
12. Git
13. Network Stack
14. Neural Network
15. Operating System
16. Physics Engine
17. Programming Language
18. Regex Engine
19. Search Engine
20. Shell
21. Template Engine
22. Text Editor
23. Visual Recognition System
24. Voxel Engine
25. Web Browser
26. Web Server
27. Uncategorized

---

## Contribution Conventions

### Quality bar (from ISSUE_TEMPLATE.md)

A tutorial must:
- Have a **guided learning path** — step-by-step articles or code broken into digestible parts.
- Build something **from scratch** — no tutorials that merely glue libraries together.
- Not be a guide for a framework or library itself.

### Adding a new entry

1. Find the correct category section in `README.md`.
2. Insert the bullet in the appropriate position (entries within a section have no strict ordering, but grouping by language is conventional).
3. Use the exact bullet format:
   ```
   * [**Language**: _Title_](URL)
   ```
4. Add `[video]` or `[pdf]` tag after the URL if applicable.
5. If creating a new category, add the `####` heading, the bullet entries, **and** a ToC anchor link.

### Adding a new category

- Add a ToC entry in the format `* [Category Name](#build-your-own-category-name)`.
- Add the section heading `#### Build your own \`Category Name\`` in the Tutorials section at the appropriate alphabetical position.
- Mirror the new category in `ISSUE_TEMPLATE.md`'s checkbox list.

---

## Git Workflow

- **Main branch:** `master`
- **Development:** feature branches off `master`, PRs merged back.
- No CI/CD — merges are manual.
- The `.gitattributes` file ensures GitHub's Linguist treats `.md` files as detectable source (so the repo shows up in language stats) but not as documentation noise.

---

## What AI Assistants Should and Should Not Do

### Do
- Edit `README.md` to add, correct, or reorganize tutorial entries.
- Maintain strict formatting consistency (bold language, italic title, bare URL, optional tags).
- Ensure every new category section has a matching ToC entry.
- Preserve alphabetical ordering of categories.
- Keep entries within a section grouped loosely by language for readability.

### Do not
- Add source code, scripts, or executables — this repo contains only markdown.
- Create subdirectories.
- Add build configuration (package.json, Makefile, etc.).
- Add CI/CD pipelines unless explicitly requested by maintainers.
- Remove or alter the CC0 license block at the bottom of `README.md`.
- Reorder the ToC or category sections without a clear reason.
- Add comments or annotations inside README entries — the format is strictly link-list.

---

## Key Files Reference

| File | Purpose |
|---|---|
| `README.md` | All tutorial content — the product |
| `ISSUE_TEMPLATE.md` | Submission checklist for GitHub issues |
| `.gitattributes` | Linguist config — do not remove |
| `codecrafters-banner.png` | Header banner image — do not rename or move |
