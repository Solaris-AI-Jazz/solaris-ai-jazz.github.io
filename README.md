# solaris-ai-jazz.github.io

The public research website for **Solaris**, Craig Vear's human–AI musicking project.
It is built by GitHub Pages with Jekyll on every push to `main`, so there's nothing to build locally.

## Where things are
| Path | What it is |
| --- | --- |
| `_interactions/` | Blog 1: Interactions posts, one Markdown file each |
| `_giese/` | Blog 2: Giese's Catalogue entries (fiction) |
| `history.md`, `archive.md`, `concepts.md`, `licence.md` | The main pages |
| `_layouts/`, `_includes/`, `assets/css/` | Page templates and the stylesheet |
| `llms.txt`, `robots.txt` | Guidance for AI agents and crawlers |

## How a post goes live
1. A T5 session (the L Matrix thread "Public dissemination") drafts the post with `published: false` in its front matter.
2. Craig reviews it.
3. Craig or the session changes it to `published: true` (or deletes the line) and pushes. The site rebuilds within a minute or two.

Every post lists the corpus sessions it draws on, under `corpus_sources`.
