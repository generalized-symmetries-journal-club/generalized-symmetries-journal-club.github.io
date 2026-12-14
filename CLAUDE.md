# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# Project overview

This repository hosts the Generalized Symmetries Journal Club website, organized by Kristian Tyn Kai Chung and originally established at MPI-PKS in Dresden.

- Website: https://generalized-symmetries-journal-club.github.io
- Hosting: GitHub Pages
- Primary branch: `main`
- Current architecture: Jekyll site built natively by GitHub Pages (no build step committed). `README.md` documents the files, the data schema, and how to add or correct entries; read it before editing content.

## Architecture in brief

- Content lives in `_data/*.yml`; `index.html` holds the prose and loops over the data via `_includes/meeting.html` and `_includes/paper.html`. Edit the YAML, never hand-write meeting HTML.
- `_config.yml` has a `hiatus` switch: while true, a status note is shown and `_data/upcoming.yml` (stale April 2025 placeholders) is not rendered.
- Styling is a single dependency-free `assets/css/main.css` (light and dark via `prefers-color-scheme`).
- GitHub Pages runs Jekyll 3.10. Keep Liquid compatible with it (no Jekyll-4-only filters). Local preview uses Jekyll 4 (see README); with Homebrew Ruby 4, Liquid must be 4.0.4+ or builds fail with `tainted?` errors.
- The archive was migrated from hand-written HTML in Dec 2026. Years were reconstructed from weekdays; `# REVIEW:` comments in `_data/meetings.yml` mark duplicate-date entries awaiting the organizer's decision. The meeting-format and mailing-list sections were removed at the organizer's request because they were out of date. The legacy page is in git history (commit 2528e0b and earlier).
- Preserved section anchors (external links may use them): `#Recordings`, `#Schedule`, `#Previous`, `#Calendar`, `#Redundant`, `#background`.

## Verification

- `jekyll build` then compare against the previous build: all hrefs from the prior version should still be present, and counts of meetings/papers/videos should match the YAML.

The journal club explores generalized symmetries and their consequences in condensed matter physics, including higher-form symmetries, non-invertible symmetries, modulated symmetries, anomalies, dualities, topological phases, and generalized symmetry breaking.

The website serves both as an organizational resource for journal club participants and as a publicly accessible scientific and pedagogical archive.

## Project objectives

- Maintain an accurate and accessible archive of past meetings, papers, presentations, and recordings.
- Communicate upcoming meetings and participation information clearly.
- Provide an entry point for condensed matter physicists interested in learning about generalized symmetries.
- Improve the discoverability and navigability of the accumulated scientific material.
- Ensure that the website remains useful independently of whether the journal club is actively meeting.

## Design principles

- Maintain a clean, distinctive academic aesthetic.
- Prioritize typography, readability, visual hierarchy, and ease of navigation.
- Avoid generic corporate styling, excessive decoration, and unnecessary animations.
- Make the extensive archive easy to browse without overwhelming visitors.
- Ensure compatibility with desktop and mobile browsers.
- Follow accessibility best practices, including appropriate contrast, semantic HTML, and keyboard navigation.
- Maintain a consistent visual language throughout the website.

## Scientific content and writing

- Use concise, natural, and scientifically precise language.
- Preserve the intended scientific meaning and technical terminology of existing content.
- Do not substantively revise scientific explanations without consulting me.
- Avoid exaggerated claims about the significance or applicability of generalized symmetries.
- When introducing scientific material, consider an audience of condensed matter theorists who may not have extensive backgrounds in high-energy physics or category theory.
- Never invent references, paper titles, author names, scientific results, or presentation details.

## Meeting archive and bibliographic data

Treat the historical meeting archive as valuable scientific data.

Preserve all available information associated with each meeting, including:

- Meeting date and year
- Presenter and affiliation at the time of presentation
- Paper or presentation title
- Paper authors
- Publication, DOI, or arXiv links
- Recording links
- Multipart presentation information
- Meeting cancellations and breaks

When modifying or restructuring the archive:

- Preserve historical information and chronological ordering.
- Distinguish presenters from the authors of the papers being discussed.
- Verify bibliographic metadata against authoritative sources such as arXiv and journal websites when correcting or adding entries.
- Preserve author name spellings, accents, and mathematical notation.
- Do not infer missing metadata without sufficient evidence.
- Do not assume that repeated papers or meeting dates are erroneous; they may represent multipart presentations or multiple talks.
- Flag ambiguous, inconsistent, or potentially duplicated entries for review rather than silently deleting them.
- Do not remove existing recordings or paper links without approval.

## Meeting information

- Do not assume that historical meeting schedules, locations, mailing lists, or contact details remain current.
- Confirm changes to organizational information with me.
- Clearly distinguish upcoming meetings from historical meetings.
- Do not automatically announce, schedule, or cancel meetings.
- Do not publish private meeting links, credentials, or participant information.

## Development

- Inspect the existing repository structure before making changes.
- Prefer simple, lightweight, maintainable solutions compatible with GitHub Pages.
- Avoid introducing frameworks, build systems, or external dependencies unless they provide a clear benefit.
- Where appropriate, separate content, presentation, and functionality to improve maintainability.
- Consider structured meeting data rather than manually maintained repetitive HTML when undertaking a substantial refactor.
- Maintain a single source of truth for meeting and bibliographic information.
- Preserve existing URLs and external links.
- Discuss substantial architectural changes or redesigns before implementing them.
- Do not modify unrelated files or overwrite existing uncommitted changes.

## Testing and validation

- Preview the website locally before considering changes complete.
- Check desktop and mobile layouts.
- Validate HTML and check for browser errors.
- Check affected external links and recording links.
- When restructuring the archive, verify that no meetings, metadata, or links have been unintentionally lost.
- Test search, filtering, sorting, and navigation functionality if introduced.
- Report unresolved errors, broken links, and limitations in testing.

## Git and deployment

- Inspect the current Git status before making changes.
- Make focused commits with descriptive commit messages.
- Do not push changes to GitHub or deploy the website without my explicit approval.
- Do not discard existing changes, force-push, or rewrite Git history without approval.
- Remember that this is a public repository. Do not commit credentials, private information, or sensitive configuration files.

## Documentation

Maintain concise documentation of the repository architecture, content organization, local preview commands, and deployment workflow.

If the meeting archive is migrated to a structured data format, document the schema and the procedure for adding, editing, and correcting meeting entries.

Update documentation whenever the architecture or maintenance workflow changes.
