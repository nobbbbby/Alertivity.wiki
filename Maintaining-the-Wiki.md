# Maintaining the wiki

## Source of truth

The main repository’s `wiki/` directory holds the reviewed Markdown sources. GitHub stores published wiki pages in a **separate Git repository**, `https://github.com/nobbbbby/Alertivity.wiki.git`. Editing this directory alone does not publish anything. Keep internal development notes in the ignored `docs/` directory out of the public wiki.

The initial pages were checked against source commit `93fdea7` on October 16, 2026. Home records the documentation scope. Recheck it against a verified Store version when preparing a release.

## Keep each explanation in one place

| Topic | Owning page |
| --- | --- |
| Documentation scope and entry points | Home |
| Build availability and first launch | Getting Started |
| Measurement definitions, system defaults, auto-switch rules | Metrics and Status |
| Configuration paths, allowed values, process limits, duration choices | Settings |
| Alert timing and permissions | Notifications and Permissions |
| Data use, retention, external services, and privacy contact | Privacy Policy |
| Process qualification and actions | Process Insights |
| Symptom-led checks and reporting | Troubleshooting |
| Design rationale and trade-offs | Design Decisions |
| Build/test workflow and code ownership | Developer Guide |

Link to the owning section instead of copying its explanation. Keep enough context at the point of action to avoid forcing readers to navigate for a basic instruction. Separate observed behavior, documented intent, and proposed improvements; design interpretation is not evidence of user research.

## Review an update

1. Edit the appropriate page in `wiki/` alongside its related code change. Keep setup and troubleshooting practical; put implementation details in the Developer Guide.
2. Verify behavior against the owning source and tests. Check both targets before claiming feature parity. Defaults live in `MonitoringPreferences.swift` and `SettingsStore.swift`; notification timing lives in `NotificationManager.swift`.
3. Keep page filenames stable because GitHub derives page URLs from them. Use the full `https://github.com/nobbbbby/Alertivity/wiki/Page-Name` URL for cross-page links. Update Home and `_Sidebar.md` when adding or renaming pages.
4. Confirm every linked wiki page has a matching Markdown filename, every repository-relative link resolves, and fenced code blocks are balanced. Preview headings, tables, links, sidebar, and footer in GitHub after publishing.
5. Review `git diff --check` and the content diff. Include the work item ID (for this initial setup, AL-76) in any commit or pull request. Documentation-only edits do not require running the app test suite.

## Initial setup

A repository administrator must enable **Wikis** in Settings → General → Features. GitHub requires saving the first page through the web UI before the wiki Git repository can be cloned. Create **Home** if the wiki is empty. Keep the existing contributor access policy; publishing these pages does not require allowing public editing.

See GitHub’s official [adding or editing wiki pages](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages) and [sidebar/footer guidance](https://docs.github.com/en/communities/documenting-your-project-with-wikis/creating-a-footer-or-sidebar-for-your-wiki).

## Publish reviewed pages

Use a fresh clone outside the main checkout. These example commands assume a POSIX shell, that your current directory is the Alertivity source checkout, and that Git can authenticate with push permission:

```sh
wiki_checkout="$(mktemp -d "${TMPDIR:-/tmp}/alertivity-wiki.XXXXXX")"
git clone https://github.com/nobbbbby/Alertivity.wiki.git "$wiki_checkout"
# Continue only if the clone succeeded.
cp wiki/*.md "$wiki_checkout/"
git -C "$wiki_checkout" status --short
git -C "$wiki_checkout" diff --check
git -C "$wiki_checkout" diff
```

Review any existing remote pages before replacing matching names. The copy preserves unrelated pages; it does not synchronize deletions. Inspect newly added files too, because an unstaged `git diff` does not show untracked content. Then stage only the reviewed page files:

```sh
git -C "$wiki_checkout" add -- \
  Home.md Getting-Started.md Metrics-and-Status.md Settings.md \
  Notifications-and-Permissions.md Process-Insights.md Troubleshooting.md \
  Developer-Guide.md Design-Decisions.md Privacy-Policy.md \
  Maintaining-the-Wiki.md _Sidebar.md _Footer.md
git -C "$wiki_checkout" diff --cached --check
git -C "$wiki_checkout" diff --cached
git -C "$wiki_checkout" commit -m 'docs(wiki): Add Alertivity guides (AL-76)'
git -C "$wiki_checkout" push origin HEAD
```

Use a commit message appropriate to later changes. If a push is rejected because the remote changed, fetch and review those changes before retrying; do not force-push. Verify the published Home page, sidebar, footer, and links. The README link becomes available from the main repository once the README change is merged and published there separately.

If a wiki page was edited directly on GitHub, bring that edit back into `wiki/` before the next publication so it is not overwritten. Use Git history to review or revert mistakes. Do not introduce a publish token or automated sync merely to update documentation manually.
