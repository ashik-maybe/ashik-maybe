# README guidelines

How to keep `README.md`, a GitHub profile page, clear, truthful, and current.
These rules apply to any person or agent, with any tool.

## Principles

- Show what the author builds and where to find more. Let the work speak.
- Never invent or infer a fact. Unverified claims stay off the page.
- No personal details in this file: no dates, contact information, or
  biography. Those live in `README.md` or the website.
- Prefer a small, honest page over a decorated one.
- This repository holds only the profile page: `README.md`, `assets/`,
  workflows, and config. Do not add app code or unrelated files.

## Sources of truth

- Project claims: that project's own repository, release, or live app.
- Contributions to others' projects: the merged pull request.
- Biography, availability, and contact: the website linked in the intro.
- Repo existence and visibility: `gh repo view OWNER/NAME`. Never link a
  private repository.
- Checks and lint rules: `.github/workflows/` and `.markdownlint-cli2.jsonc`.
- If a source and the page disagree, the source wins. If two sources disagree,
  leave the page as it is and report it.

## Facts that expire

Check these on every update, even if the task is about something else.
Fix them if the task allows edits to that text; otherwise report them.

- Degree status and expected graduation, as written in the intro. Once that
  date has passed, do not assume it happened. Use what the website says. If it
  says nothing, remove the date and report it.
- Availability line. Keep it only while the website or the author confirms it.
  If neither does once the degree date has passed, remove it and report it.
- Counts (tests, releases, servers, frameworks) and states (merged, published,
  maintained, works offline). Recheck at the source.
- Links, including ones that still load but now point at archived or
  replaced work.

## Decisions already made

Do not reopen these unless the author asks.

- Keep the pronunciation note in the h1 and the meme with its caption.
- Contact links stay plain.
- No badges, stats cards, tables, or snake animations.
- The page has three h2 sections in this order: "Projects", then "Open source
  contributions", then "Also around". The author's own work comes before
  contributions to others' projects.
- Contributions to others' projects belong under "Open source contributions",
  one bullet per merged pull request. Do not mix them into "Projects".
- Secondary work goes under "Also around" as one bullet per line, not prose.
- Link each of the six classless CSS frameworks individually: Material You 3,
  Bauhaus, neo-brutalist, Metro, Apple, and minimalist mono.
- Dotfiles belong on the page: `dotfiles`, `dotfiles-umbriel`, and
  `dotfiles-niri-noctalia`.
- Do not reorder the main list just to match dates. Reordering by strength of
  evidence is fine.

## Decide or ask

Decide without asking: typos, grammar, broken links with an obvious new home,
stale counts, and wording that overstates what a source shows.

Ask first: adding, removing, or reordering projects; adding or removing a
section; changing the intro (except as under "Facts that expire"), contact
links, image, or CI; reversing a decision above.

If no one can answer, make no change to that item and report it.

## Structure and form

- Order: short introduction, "Projects", "Open source contributions",
  "Also around", then decoration.
- Optimize for scanning. The introduction, stack, availability, and contact
  links should fit in the first screen.
- Order projects by strength of evidence (shipped releases, merged work,
  tests, real use), not by date.
- Each project gets a link and a short, plain description of what it does.
  Aim for about 12 to 18 words that keep the evidence (releases, tests,
  offline). Do not let a bullet turn into a paragraph.
- Keep secondary notes brief. Use a list, not prose paragraphs.
- GitHub-flavored Markdown with basic inline HTML. No custom CSS, scripts, or
  remote embeds.
- One h1, then h2 sections. No skipped levels.
- Use lists for project entries. They hold up on small screens.
- Every link should lead somewhere new. Do not link back to the profile.
- Every image needs plain alt text. No image above the introduction.
- Total image size stays under 500 KiB (512000 bytes). Prefer WebP to GIF.
- Short, plain sentences. No em dashes, buzzwords, or skill bars.

## Update checklist

1. Read this file, `README.md`, and the sources for anything you will touch.
2. Check "Facts that expire".
3. Make the smallest change that improves accuracy or clarity.
4. Change assets only when the page needs it.
5. Run the checks below.
6. Report what changed, what you could not verify, and what needs an answer.
7. Do not commit or push unless asked. If asked, follow the style in `git log`.

## Verification

Run from the repository root:

```sh
npx markdownlint-cli2 "**/*.md"
lychee --no-progress --max-retries 2 README.md
du -cb assets/* | tail -n 1   # must be under 512000
```

- CI runs lint on pushes to `main` and on pull requests. It checks links on
  pushes to `main` and every Monday.
- If a tool is missing, say which check did not run. Do not call it passed.
- A passing link check does not show that a claim is true.
