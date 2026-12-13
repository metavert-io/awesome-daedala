# Contribution guidelines

Thank you for adding to Awesome Daedala. This list is for things made with [Daedala](https://github.com/metavert-io/daedala): scenes and simulations, plugins, tools that work with it, and material that teaches it.

Please note that this project is released with a [Contributor Code of Conduct](code-of-conduct.md). By taking part in it you agree to its terms.

## What gets in

An entry is added when it meets all of these:

- **It is made with Daedala.** Its scenes are Daedala graphs, or it is a Daedala plugin or a tool that drives Daedala. A project that only renders with three.js, or only mentions Daedala, does not count.
- **Its link works.** The link opens a public page: a repository, a live page, a video or a write-up. It is not a login wall, a download prompt or a link shortener.
- **It has a one-line description.** One sentence that says what it is and what it simulates or does, in plain words.
- **A showcase entry comes with a screenshot.** At least one picture of the real thing running: no mock-ups, debug overlays or editor windows. Up to four are welcome.
- **A plugin loads.** `daedala plugin add <source>` reviews it without errors on a current Daedala, and its own checks pass (`daedala plugin test <name>`).
- **It is not a duplicate.** Search the list first. A new version of something already listed is an edit to its entry, not a new one.

Things that do not get in: work that is not yet runnable, entries that are mostly advertising, and descriptions written to sell rather than describe.

## Where it goes

| Section | For |
|---|---|
| Showcase | Scenes, simulations, demos and sample projects |
| Plugins | Plugins that add ops, solvers, page nodes, commands or presets |
| Tools and integrations | Editors, agents, MCP clients, build tools and anything else that works with Daedala |
| Learning | Guides, tutorials, talks and write-ups about using Daedala |

The Official and Built-in examples sections list what ships with Daedala itself; they change with Daedala's repository.

## Entry format

Every entry is one line:

```markdown
- [Name](https://link) - Description.
```

- The name is the project's own name, with its own casing.
- A dash with a space on each side separates the link from the description.
- The description starts with a capital letter and ends with a period.
- Say what it is and what it does, specifically: what is simulated, which solvers it relies on, what you can do with it. Leave out words like "awesome", "amazing" or "powerful", and leave out prices.
- New entries go at the end of their section.

### Showcase pages

A showcase entry can link straight to the project, or to a page of its own in this repository. A page is the way to go when the project has no public page that shows it well. To add one:

1. Add the pictures as JPEG files in `media/<slug>/`: at most 1600 pixels wide and 250 KB each, two to four of them, with nothing broken and no debug overlays.
2. Write `showcase/<slug>.md` with the same parts as the pages already there: a picture at the top, what it is, **What is simulated**, **Daedala ops and solvers** (the ops its scenes use, and the solvers and nodes its page imports), and the pictures. Give every picture alt text that says what it shows.
3. Link the entry in `readme.md` to `showcase/<slug>.md`.

## Making the pull request

1. Fork the repository and make one branch per entry.
2. Add the entry, and its page and pictures if it has them.
3. Open a pull request titled `Add <name>`. The template asks for what is needed.
4. A maintainer reviews it. Expect questions if the description or the pictures need work.

To fix or remove an entry (a dead link, an abandoned plugin, a better description), open a pull request saying why.

## Updating your pull request

Sometimes a maintainer will ask you to change something before merging. There is no need to open a new pull request: push the changes to the same branch and they show up in it.
