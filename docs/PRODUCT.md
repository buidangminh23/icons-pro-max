# Product

## Who it is for

- Coding agents and developers who need a real brand mark or UI glyph in a web page, app or document. (README, skills/icons-pro-max/SKILL.md)

## The job

- A catalog of payment and QR marks, social marks, download badges, UI glyphs, technology logos, AI provider marks, connector icons and Microsoft product icons, with the rules for using them. (skills/icons-pro-max/SKILL.md)

## Main flows

- Pick the group first: a brand gets its exact asset, a concept gets a lucide glyph; never substitute one for the other. (skills/icons-pro-max/SKILL.md §0)
- Copy only the selected assets and their notices into the current project, after inspecting its own conventions. (skills/icons-pro-max/SKILL.md)
- Add an icon: classify, add the official asset, record its origin in `assets/SOURCES.md`, update the catalog in the same change, check accessibility and rendering. (skills/icons-pro-max/SKILL.md §10)

## Deliberately not done

- No redrawn, retraced, recoloured or restretched brand logos, and no look-alike stand-ins. If no official mark exists, say so instead of drawing one. (skills/icons-pro-max/SKILL.md §9, §10)
- No personal pay codes or account details are bundled or read; ask the user for their own data only when the task needs it. (skills/icons-pro-max/SKILL.md)
- Microsoft marks only identify the product and imply no endorsement. (skills/icons-pro-max/SKILL.md)

## Invariants

- Every mark is a real asset with a recorded origin. (README, skills/icons-pro-max/assets/SOURCES.md)
- The `license` field stays `SEE LICENSE IN LICENSE` because brand marks under `assets/` are outside MIT; do not change it to "MIT".
- Plugin paths, assets, notices and package checks stay aligned. (AGENTS.md)
- A change reaches installed agents only through a published release.
- The finished work is released without waiting to be asked, once the checks pass.
- The skill appears on the maintainer's website; `web-card.json` numbers must be measurable from the repository, with evidence.

See also `README.md` and `.github/CONTRIBUTING.md`.
