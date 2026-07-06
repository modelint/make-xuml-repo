# Playbook: README banner (GitHub light+dark + PyPI) & version bump / publish

A reusable procedure for any GitHub-hosted, PyPI-published Python project. Written to be handed to a
project agent. Replace every `<PLACEHOLDER>` with the project's real value.

---

## Part A — A README banner that looks good on GitHub (light **and** dark) *and* on PyPI

### The constraints that shape everything (read these first)

These are the non-obvious rules that make most "just add an image" attempts fail on one platform:

1. **PyPI ignores relative image paths.** GitHub resolves `docs/img/x.png` against the repo, but PyPI
   does not. The README must reference images by **absolute `https://` URL** (typically the GitHub raw
   URL) or the image simply won't appear on the PyPI page.
2. **PyPI sanitizes the README HTML** (`readme_renderer` + `bleach`). A plain `<img>` survives (with
   `src`, `alt`, `width`, and a wrapping `<p align="center">`), but **`<picture>` and `<source>` are
   stripped**. So theme-switching via `<picture>` works on GitHub but is thrown away on PyPI.
3. **PyPI is single-background, no theme switch.** GitHub has light and dark themes; PyPI does not.
4. **SVG with external/relative raster refs won't render** on GitHub (external resources blocked) or
   reliably on PyPI. Ship a **self-contained flat PNG** instead.
5. **PyPI only refreshes the description on a *new release upload*** — editing the repo README does
   **not** update the PyPI page. (See Part B.)

### The reliable recipe: one self-contained image, everywhere

Make the banner carry **its own background** — a solid panel / card / "blueprint" field with an opaque
fill — so it reads identically on GitHub light, GitHub dark, and PyPI. Then a **single `<img>` with an
absolute raw URL** works on all three, and you need no `<picture>` and no second asset.

Design rules for a theme-neutral image:
- Put text/labels **on the image's own background**, never relying on the page behind it.
- Light text (e.g. white) + one accent color for emphasis (e.g. yellow for a command) reads on any theme.
- Rasterize any embedded icons; export a flat **PNG** at ~2× the display width for retina.

Markup — place directly under the H1 title in `README.md`:

```html
<p align="center">
  <img src="https://raw.githubusercontent.com/<OWNER>/<REPO>/<BRANCH>/<PATH-TO>/banner.png"
       alt="<one concise sentence describing what the project does>"
       width="720">
</p>
```

- `<BRANCH>` is the branch the image is committed on — usually `main`. **The PNG must exist at that
  exact URL** or it 404s on PyPI and on the GitHub `main` view. (While working on a feature branch, the
  `main` URL will look broken until you merge — that's expected.)
- Keep `width` modest (e.g. `720`) so it's a banner, not a wall of image.

### Alternative — only if you must keep transparent / background-less art

Use `<picture>` for GitHub dual-theme with an `<img>` fallback for PyPI:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="<ABS-URL>/banner-dark.png">
  <img src="<ABS-URL>/banner-light.png" alt="<description>" width="720">
</picture>
```

PyPI strips `<picture>`/`<source>` and shows the `<img>` fallback, so point the fallback at the light
variant. This means two assets and more moving parts — **prefer the single self-contained image above.**

### Verify before you rely on it

1. **Commit the PNG to the branch named in the URL** (and merge to that branch).
2. **Confirm the README survives PyPI's sanitizer** (renders it exactly as PyPI will):

   ```bash
   python -m venv /tmp/rr && /tmp/rr/bin/pip install -q "readme_renderer[md]"
   /tmp/rr/bin/python - <<'PY'
   import readme_renderer.markdown as md, pathlib, re
   html = md.render(pathlib.Path("README.md").read_text())
   assert html, "PyPI would REJECT this README"
   print("img survives:", bool(re.search(r'<img[^>]*banner', html)))
   PY
   ```

3. **Eyeball the PNG on light and dark canvases** (ImageMagick):

   ```bash
   magick banner.png -background white     -flatten /tmp/on_light.png
   magick banner.png -background '#0d1117' -flatten /tmp/on_dark.png   # GitHub dark bg
   ```

---

## Part B — Bump the version and (re)publish to PyPI

**Prerequisites**
- `~/.pypirc` with a `[pypi]` section using an API token (`username = __token__`, `password = pypi-…`).
- `build` and `twine` available in the project environment.
- A clean working tree.

**Pick the bump level:** `patch` = docs/bug fixes · `minor` = additive/backward-compatible ·
`major` = breaking changes.

```bash
# 1. Bump: updates the version in the configured files, commits, and tags (via bump2version).
bumpversion patch                 # or: minor / major

# 2. Build fresh artifacts.
rm -rf dist build
python -m build

# 3. Validate metadata AND that the long description will render on PyPI.
python -m twine check dist/*

# 4. Publish. IRREVERSIBLE — a version can never be overwritten or re-uploaded.
python -m twine upload dist/*

# 5. Push the bump commit + tag, then advance your release branch.
git push origin <WORK-BRANCH>
git push origin v<NEW-VERSION>
git checkout main && git merge --ff-only <WORK-BRANCH> && git push origin main
```

**Gotchas**
- **Versions are immutable.** You can never overwrite or delete-and-reuse a version on PyPI. If a build
  is wrong, bump again.
- **The PyPI page (incl. the banner) updates only on this new release** — not on a repo edit alone.
- If the banner URL points at `main`, the image must be **on `main` at release time**, or the PyPI page
  shows a broken image.
- Check what's already published before bumping if unsure:
  ```bash
  curl -s https://pypi.org/pypi/<PROJECT>/json \
    | python -c "import sys,json;print(sorted(json.load(sys.stdin)['releases']))"
  ```
- **When in doubt, dry-run on TestPyPI first:** `python -m twine upload --repository testpypi dist/*`
  (needs a separate TestPyPI account/token; its versions are also immutable, but it's a sandbox).
- Keep the actual `twine upload` a deliberate, human-authorized step — it's the one irreversible,
  outward-facing action in this flow.

---

## Quick checklist

- [ ] Banner image is self-contained (its own background); reads on light **and** dark
- [ ] PNG committed to the branch used in the absolute raw URL
- [ ] README uses `<img>` + absolute raw URL (optionally wrapped in `<p align="center">`)
- [ ] Verified the README survives `readme_renderer`
- [ ] `bumpversion` → `python -m build` → `twine check` → `twine upload`
- [ ] Pushed the bump commit + tag; branches synced
- [ ] Confirmed the live PyPI page shows the banner
