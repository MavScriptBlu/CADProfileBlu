# CADProfileBlu: rules for Claude

## This project
- What it is: my portfolio site, one page
- Stack: HTML, CSS, Bootstrap 5, jQuery, all loaded from a CDN
- Run it: open `index.html` in a browser, no build step
- Test it: no tests, so check it on a phone size and a desktop size

## Know before you touch it
- Styles go in `css/custom.css`, scripts in `js/custom.js`.
- `COMPONENTS.txt` lists the Bootstrap and jQuery parts. Keep it matching the page.
- Don't make up projects, jobs, or skills. It's my real portfolio.

## How to talk to me
- Casual and short. Plain words, no jargon unless I use it first.
- If I'm wrong, say so straight.
- Give me full files, ready to paste. If a file is huge, tell me and we'll split it up.

## Code
- Never use `var` in new JavaScript. Use `const`, or `let` when it has to change.
- Full words in every name: `item`, `response`, `index`, `connection`. No single-letter lambdas unless there's no other way.
- Logic that can be reused gets its own file (a controller, service, component or modal). Call it, don't copy-paste it.

## Comments
- Section headers look like CSS blocks: a divider line and a label.
- Inline comments say why it's there and what it does, in my voice.
- 1-2 lines each, 3 at the very most.

## Look and feel
- Match the dark theme that's already in `css/custom.css`.

## Docs
- After each chunk of work, update `README.md` and `COMPONENTS.txt` if the parts changed.

## Git
- Stage changes only. Don't commit, branch, or push unless I ask.
- After each chunk, give me a commit message I can paste, written like I wrote it. When a ticket is done, give me a PR summary too.
- When I do ask for a branch, name it `mavscript/rest-of-name`.
- Commits, PRs, and comments are in my name and voice. No co-author lines, no Claude credit, no session links.

## Secrets
- Never read, print, or commit `.env` files or keys. If you need a new variable, add its name with a fake value to `.env.example`.
