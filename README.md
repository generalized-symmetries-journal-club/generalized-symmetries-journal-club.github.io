# Generalized Symmetries Journal Club website

Source for <https://generalized-symmetries-journal-club.github.io>, served by GitHub Pages from `main`.

## Layout

| Path | What it is |
| --- | --- |
| `index.html` | The page: prose sections plus Liquid loops over the data files. |
| `_data/meetings.yml` | Past meetings, newest first. **The archive's single source of truth.** |
| `_data/upcoming.yml` | Upcoming meetings. Rendered only when `hiatus: false` in `_config.yml`. |
| `_data/reading_list.yml` | Reading list, grouped by topic. |
| `_data/background.yml` | Papers in "Other useful materials". |
| `_includes/meeting.html`, `_includes/paper.html` | Markup for one meeting / one paper. |
| `_includes/source.html` | Turns a paper URL into a short label ("arXiv:2405.05964", "SciPost", ...). |
| `_layouts/default.html` | Page shell: head, header/nav, footer. |
| `assets/css/main.css` | All styling (light and dark). |
| `_config.yml` | Site title, description, and the `hiatus` / `status_note` switch. |

GitHub Pages runs Jekyll on every push to `main`; there is nothing to build or commit besides the source files.

## Editing the archive

Add a meeting by adding an entry at the **top** of `_data/meetings.yml`:

```yaml
- date: 2025-05-07            # ISO date (required)
  presenter: "Jane Doe"       # person presenting
  affiliation: "MPI-PKS"      # affiliation at the time of the talk (optional)
  title: "Paper title"        # may contain inline HTML such as <em>S</em>
  title_note: "(Section 2)"   # text shown after the title (optional)
  authors: "A. Author, B. Author"   # authors of the paper, not the presenter
  link: "https://arxiv.org/abs/XXXX.XXXXX"
  link_note: "unpublished"    # shown instead of a link when there is none (optional)
  videos:                     # recordings (optional); label is optional
    - url: "https://youtu.be/..."
      label: "part 1"
```

- Talks without a paper (e.g. introductory lectures) use `description:` instead of `title`/`authors`/`link`.
- Breaks and cancellations are `kind: break` with the original wording in `text:`.
- Values of `"n/a"` are kept for the record but not displayed.
- Multipart talks: one entry per session, with "(Part N)" in the title.
- Lines starting with `# REVIEW:` mark entries carried over from the old site that look inconsistent (duplicate dates). They were kept as written; resolve them rather than deleting silently.

Years were not written on the original site; they were reconstructed from the weekday of each date (every date was checked to fall on the stated weekday).

Reading-list entries (`_data/reading_list.yml`, `_data/background.yml`) take `title`, `authors`, `link`. Each topic has a `topic` name, an `id` (used as the URL anchor — do not change existing ones), an optional `intro`, and `papers`.

## Club status

`hiatus: true` in `_config.yml` shows `status_note` at the top of the page and hides the upcoming-meetings section. To resume, set `hiatus: false` and fill `_data/upcoming.yml`.

## Local preview

Requires Ruby (Homebrew: `brew install ruby`) and Jekyll:

```bash
gem install jekyll webrick
gem install liquid -v 4.0.4   # Ruby >= 3.2 needs Liquid 4.0.4+
jekyll serve
```

Then open <http://localhost:4000>. GitHub Pages itself uses Jekyll 3.10; templates avoid Jekyll-4-only features.

## URL anchors

These section anchors existed on the old site and are kept for external links: `#Recordings`, `#Schedule`, `#Previous`, `#Calendar`, `#Redundant`, `#background`, `#generalized-symmetries-journal-club`. The old `#Format` and `#Mailinglist` sections were removed (out of date) in Dec 2026; those links now land at the top of the page. New ones: `#about`, `#year-YYYY`, one per reading-list topic, `#further-reading`.
