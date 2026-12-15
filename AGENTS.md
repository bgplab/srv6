# AGENTS.md

Guidance for AI coding agents (and humans) working on the **Open-Source SRv6 Configuration Labs** repository. The labs will be published at <https://srv6.bgplabs.net/>; the upstream repository is <https://github.com/bgplab/srv6>.

## What this repository is

A (future) collection of hands-on Segment Routing over IPv6 (SRv6) lab exercises based on the sample SRv6 lab topologies. The repository currently contains only the website scaffolding: there are **no lab exercises yet**. The home page (`docs/index.md`) and `README.md` list the sample topologies; each entry links to its lab directory in the [SRv6 examples repository](https://github.com/ipspace/srv6-examples) (for example, `https://github.com/ipspace/srv6-examples/tree/main/1-intro/1-isis`). There are no blog posts describing individual scenarios yet; when one is published, link it from the entry and turn the directory link into a `(topology)` link (the format used on the [SR-MPLS labs](https://github.com/bgplab/sr-mpls) home page).

Use the sibling projects ([BGP labs](https://github.com/bgplab/bgplab), [IS-IS labs](https://github.com/bgplab/isis), [VXLAN/EVPN labs](https://github.com/bgplab/evpn), [SR-MPLS labs](https://github.com/bgplab/sr-mpls)) as the reference for the structure of lab directories, docs pages, and lab templates when adding lab exercises.

## Repository layout

| Path | Contents |
|------|----------|
| `docs/` | MkDocs source. `docs/index.md` (the site home page) lists the sample topologies (links to their lab directories) grouped by category (`#basic`, `#services` anchors); `docs/99-about.md` describes the project history. |
| `defaults.yml` | Project-wide netlab defaults that future lab topologies will pull in (`defaults.sources.extra: [ ../../defaults.yml ]`): default device (`frr`, the device used by the sample topologies; SRv6 isn't supported on every _netlab_ device), provider (`clab`), external-device group (`frr`), hosts (`linux`), plugin search path. |
| `mkdocs.yml` | Site configuration and **explicit navigation**; also enables the `llms.txt` hook (see below). |
| `_mkdocs_theme/` | Git submodule (`bgplab/mkdocs-theme`) with the custom MkDocs theme, shared with the other bgplabs.net sites. |
| `_html/` | Generated site output (git-ignored). Never edit it. |

## Building the documentation site

```bash
git submodule update --init          # fetch _mkdocs_theme
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements-dev.txt
mkdocs serve                         # live preview at http://127.0.0.1:8000
mkdocs build --strict                # writes the site to _html/
```

The `_mkdocs_theme/hooks/llmstxt.py` hook (enabled in `mkdocs.yml`) publishes the Markdown source of every page next to its HTML page, adds a `<link rel="alternate" type="text/markdown">` to every page, and generates `/llms.txt` from the navigation. Its settings are in `extra.llmstxt` in `mkdocs.yml`. A page's description in `llms.txt` (and in its `<meta name="description">` element) is the `description` field of its YAML front matter or (when there is none) its first top-level paragraph, so start every page with a paragraph that summarizes it. Add a `description` (at most 160 characters, so search engines don't truncate it) when the first paragraph doesn't work as a summary (for example, when it ends with a colon introducing a list). Quote the value: MkDocs silently renders invalid front matter (for example, an unquoted value containing `: `) as page text.

## Checks

`.pre-commit-config.yaml` runs `yamllint` (config in `.yamllint`: 120-char lines, non-indented sequences, `truthy` disabled). Install the development tools with `pip install -r requirements-dev.txt` and run the checks manually before proposing changes:

```bash
yamllint $(git ls-files '*.yml')
mkdocs build --strict
```

Check the `mkdocs build` output for warnings (broken links, pages missing from the navigation).

## Adding a lab exercise

When converting a sample topology into a lab exercise (`<category>/<id>-<slug>`, for example `basic/1-intro`):

1. Create the lab directory with `topology.yml` (first line: a comment with the lab title; `defaults.sources.extra: [ ../../defaults.yml ]`; quoted `version:`), optional `validate.yml`, and `README.md`.
2. Write the docs page in `docs/<category>/<lab>.md` (put images next to it).
3. Add the page to the `mkdocs.yml` `nav:` and replace the topology link (and the blog post link, if any) in `docs/index.md` and `README.md` with a link to the new lab (`<category>/<lab>.md` in `docs/index.md`, the lab directory in `README.md`).
4. Once there are labs in the repository, add the `_template/`, `.devcontainer/`, installation, GitHub Codespaces, and "Upcoming labs" pieces modeled on the sibling projects, and update this file.

## Writing style

- American English, second person ("you'll configure…"), concise.
- _netlab_ in italics; commands in **bold** within prose (**netlab up**), file names and paths in `code`.
- Node names are lowercase in commands (`netlab connect pe1`) and uppercase in prose (PE1, P).
- MkDocs extensions available: footnotes, abbreviations, admonitions (`!!! Tip`, `!!! Warning`), `def_list`, `attr_list` (`{#anchor}`), `sane_lists`, `smarty`, `nl2br`.
- Printouts in fenced code blocks, usually taken from FRRouting.
- Capitalize titles according to the Chicago Manual of Style (18th edition): capitalize the first and last words and all major words; lowercase articles (a, an, the), coordinating conjunctions (and, but, for, or, nor), *to* and *as*, and prepositions of four or fewer letters (in, on, with, over); capitalize longer prepositions (Between, Through). Capitalize both parts of hyphenated words (Dual-Stack, BGP-Free). Keep titles consistent across lab topologies, READMEs, docs pages, `mkdocs.yml`, and the index pages.

## Things to avoid

- Don't commit netlab-generated files (`clab.yml`, `Vagrantfile`, `hosts.yml`, `ansible.cfg`, `group_vars/`, `host_vars/`, `node_files/`, `netlab.snapshot.pickle`) or solution files (`*.solution.*`, `solution/`, `solved/`).
- Don't edit `_html/` or the `_mkdocs_theme` submodule (theme changes belong in the theme repository).
- Don't change `defaults.yml` device/provider settings as part of a content change.
