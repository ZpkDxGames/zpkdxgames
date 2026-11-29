# Profile README and dashboard

The profile leads with a native Markdown introduction and selected projects. A static SVG banner uses graphite, midnight navy, and muted blue. GitHub activity and its source notes sit inside a collapsible section. The portfolio text, links, and tables remain readable with images disabled.

## Maintain the profile

Edit `config/dashboard.json` for the introduction, portfolio link, project groups, and ecosystem directory. Use the public repository slug for each link. Group dashboard and service components with their parent project. Check release assets and project manifests before changing status or stack labels.

Run the offline checks from the repository root.

```sh
python3 scripts/dashboard.py
python3 scripts/dashboard.py --check
python3 -m unittest discover -s tests -v
```

The first command renders from the committed snapshot. It uses no network. The second validates the checked-in README and SVGs. Commit the source and generated changes together.

`python3 scripts/dashboard.py --refresh` collects a fresh public snapshot before rendering. The existing workflow runs twice daily, on selected changes to `main`, and by manual dispatch. A failed collection leaves the last good snapshot and generated profile in place. Review branches render offline, and published snapshots retain their UTC time and calendar source.

## Metric definitions

- **Public repos:** public repositories owned by the profile, including this profile repository and forks.
- **Original projects:** public, non-fork repositories, excluding this profile repository. Archived originals remain included.
- **Profile contributions:** the contribution calendar's count for the most recent 365 calendar days, including today (UTC). This is GitHub's contribution definition, not a commit count. It may include anonymized private activity if the owner publishes that count on their profile.
- **Active days:** days with at least one profile contribution in the same window.
- **Weekly contribution columns:** twelve calendar weeks beginning Monday, on a linear zero-based scale. The current week is incomplete. No line or area series is overlaid.
- **Daily contribution map:** a separate heatmap using the same twelve-week window and a monotonic logarithmic color intensity scale. Future days are visibly unfilled. Active and elapsed days refer only to this window.
- **Activity by weekday:** a separate dot plot grouping all contributions in the headline 365-day calendar by weekday. Dot positions use a linear zero-based scale; these are totals, not averages or hours worked. The seven totals sum to the headline contribution count.
- **Language mix:** GitHub language bytes aggregated over public original repositories, excluding this profile repository. This measures checked-in code, not proficiency or time spent. The five largest languages are shown individually; the remainder is grouped as Other.

The collector paginates repositories, never includes private repositories, and checks full calendar coverage. It uses GraphQL when an Actions token is available; the public HTML contribution calendar is a validated fallback. Calendar tooltips supply exact counts, never inferred counts from color levels. An unavailable API or incomplete response fails the refresh before any generated assets are replaced. The last dated snapshot stays visible.

## Graphics and accessibility

The banner uses a single static SVG with no embedded text. The contribution and language charts retain 900-unit wide and 420-unit mobile variants. GitHub uses the mobile chart sources at widths up to 600px. The mobile source points to the published profile assets and the wide fallback follows the README branch. Chart text is paired with descriptive alt text and native tables for headline counts, weekday totals, and language shares. The SVGs have no external scripts, fonts, or images. The charts respect reduced-motion preferences.

A public repository can appear in the project directory before a scheduled refresh counts it. The project links reflect the curated configuration and the activity totals reflect the recorded snapshot date.
