# Zensical migration TODO

Flagged during the MkDocs → Zensical migration (2026-12-01). Neither item
blocks the cutover; both are documented here rather than fixed or
fabricated, per the fleet rollout's standing policy.

## Third-party `glightbox` plugin is silently dropped by Zensical

`mkdocs.yml` enables the `glightbox` plugin, which turns images marked
`class="glightbox"` into a lightbox/zoom overlay (used on the cover image
at least). Zensical ignores all third-party MkDocs plugins: the build
succeeds with no error, and the `class="glightbox"` markup still renders,
but the plugin's JS/CSS bundle is never emitted into `site/`. Under
Zensical, clicking one of these images now opens the raw image file
instead of the overlay — a real (not cosmetic) feature loss, but not
critical to the book's core functionality. No fix exists without
reimplementing the lightbox behavior from scratch; left as a known gap.

## Missing MicroSim index-page cover image

`docs/sims/index.md` has `image: sims/index-screen-image.png` in its
frontmatter, but that file was never generated — it doesn't exist on disk.
This is a pre-existing content gap (not introduced by the migration): the
MicroSims list page simply has no social-preview card image yet. Add a
real screenshot/graphic at `docs/sims/index-screen-image.png` to close
this gap.
