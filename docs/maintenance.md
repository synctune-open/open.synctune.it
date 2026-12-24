# Content and assets

## Edit the page

The complete branch site lives in `index.html`, with the privacy and cookie
policy in `privacy.html`. Update the policy before the site stores data or loads
anything from another host. Edit its project entries,
descriptions, availability labels and links directly. There is no content API,
JavaScript or generator.

Keep this page focused on this branch's work. Do not name or promote sibling
branches here; `synctune.it` is the only site with the branch-family overview.
A simple link back to the company can remain.

`assets/styles.css` contains the shared layout. `assets/brand.css` contains
this branch's approved accent and visual motif. Each branch repository ships
its own files; no website depends on another website's CSS or assets.

## Project links and confidentiality

The catalog is based on the branch's public GitHub profile and Matteo's public
project directory. Public source links use verified current repositories.
Porto, SendBox, SendBox Fleet and Stainless live in `porto-containers`,
`sendbox-dev` and `stainless-browser`; other projects may still be under
`mbianchidev`. Resolve a repository with
`gh api repos/OWNER/NAME --jq '.full_name, .visibility'` before linking it, and
link only public repositories.
Update the company directory on `synctune.it` when changing branch entries.

When a project has a working live app, demo or website, link it first and the
source second, inside a `<div class="card-links">`. Mark archived repositories
with the Archive label.

Keep private projects unlinked and label their availability. Do not invent
release dates, store listings, testimonials or product screenshots.
Keep archived work and partner projects distinct from current releases and
company-owned projects.

Customer identities, logos, private repositories and delivery details must not
be added without authorization.

Matteo's personal site is linked at `mbianchi.dev`. Porto
(`https://porto.synctune.it`), SendBox (`https://sendbox.synctune.it`) and
Stainless (`https://stainless.synctune.it`) have their own websites; link the
website first and the source second. Denote, Open Playlist and Moguri also have
independent websites. This repository does not build or deploy any of them.
FIRE Tools is a partner project from Fire Tools Inc, not a Synctune branch.

## Brand source and rights

Synctune family artwork and unmodified font files come from the private
`synctune-io/branding` repository, approved snapshot `55764ef`. Use the branch's outlined SVGs without changing
their colors, proportions, padding or orientation.

Ink is `#111214` and paper is `#F5F2E9`. The branch accent in `brand.css` matches
its approved palette. Use accent on ink, paper on ink or ink on paper for text;
ink on an accent has the same contrast ratio as the approved reverse pair.
Do not use the bright accent as body text on paper.

The display face is Bricolage Grotesque, body text uses Work Sans, and metadata
uses DM Mono. Unmodified fonts are bundled in `assets/fonts/`; their original
SIL Open Font License notices are in `assets/fonts/licenses/`. Keep those
notices. No new license or trademark clearance is implied for brand artwork.

No scripts, CDN resources, analytics, cookies, embedded media, forms or booking
widgets load on this site. Linked services have their own policies. Update the
page's privacy note if this behavior changes.

## Porto logo

The Porto showcase uses `assets/projects/porto.svg`, an unmodified copy of
`ui/public/favicon.svg` from `porto-containers/porto` at commit
`4b9dbdb0501c2d515c524108dde04d7c98f30c2c`. Keep the original icon and the
MIT notice in `assets/projects/licenses/porto-MIT.txt`. It is bundled locally;
the Synctune Open symbol remains the identifier for the branch itself.

## Before publishing a change

Describe what the tools do, without explaining branch focus or website
independence. Use verified project marks, not branch-symbol or framework-icon
placeholders. Copy marks from the source repository's default branch, not from
unmerged pull requests. `assets/projects/provenance.json` records local artwork, original
source revisions, checksums and retained notices. Keep asset copies inside this
repository so the site does not rely on a sibling website.

Preview narrow and wide screens. Check local assets, anchors, outbound
destinations and keyboard focus. Open the privacy disclosure with the keyboard.
Keep `CNAME`, canonical URLs, `robots.txt` and `sitemap.xml` consistent if the
hostname changes. No install or build step is required.
