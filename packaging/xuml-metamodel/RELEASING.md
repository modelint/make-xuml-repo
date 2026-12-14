# Releasing a new `xuml-metamodel` version

How to publish a metamodel change to PyPI so that `xuml-populate` can pick it up.

`xuml-metamodel` ships two files generated from a single parse of the `.xcm` files: `mmdb.ral` (the empty
schema) and `mmclass_nt.py` (the `_i` named tuples). They must always come from the same generation, so
never copy or edit either one by hand.

| What | Where |
|---|---|
| Metamodel source | `src/make_xuml_repo/metamodel/*.xcm`, `mm_types.yaml` |
| **Schema version** (the only place to bump) | `src/make_xuml_repo/metamodel/schema_version.txt` |
| Package skeleton and build script | `packaging/xuml-metamodel/` |
| Build outputs (git-ignored) | `packaging/xuml-metamodel/xuml_metamodel/`, `dist/`, `*.egg-info/` |

The schema version is independent of the `make-xuml-repo` tool version. Do not use `bumpversion` here; it
bumps the tool.

## Environment

`build_package.py` imports the *installed* `make_xuml_repo`, so the `make-xuml-repo-py313` venv must have an
editable install. With a regular install, the build either fails or silently packages an old metamodel.
If the check in step 2 shows a `site-packages` path, run this from the repo root:

```bash
source /Users/starr/SDEV/Environments/make-xuml-repo-py313/bin/activate
$VIRTUAL_ENV/bin/python -m pip install -e ".[build,dev]"
```

The commands below use `$VIRTUAL_ENV/bin/python` because `python` is aliased to the system 3.13 in zsh,
and the alias wins even when the venv is active.

## 1. Choose the version

`xuml-populate` pins `xuml-metamodel>=1.0.0,<2.0.0`, so it accepts any 1.x release automatically.
Anything that could break it therefore needs a **major** bump.

| Change | Bump |
|---|---|
| Class removed or renamed; attribute added, removed, renamed or reordered | major |
| Identifier, reference or type change that could reject data that populates today | major |
| New class or relationship that existing population code can ignore | minor or patch |
| Constraint loosened, with the tuples unchanged | patch |

Adding an attribute is breaking: the named tuples have no defaults, so existing `Foo_i(...)` calls fail.

Edit `schema_version.txt`. The build copies the version everywhere else.

## 2. Build and check

```bash
source /Users/starr/SDEV/Environments/make-xuml-repo-py313/bin/activate
cd packaging/xuml-metamodel

# Must print a path under this repo's src/, not site-packages
$VIRTUAL_ENV/bin/python -c "import make_xuml_repo; print(make_xuml_repo.__file__)"

rm -rf dist build *.egg-info        # the script does not clear old builds
$VIRTUAL_ENV/bin/python build_package.py --build
$VIRTUAL_ENV/bin/python -m twine check dist/*
```

`dist/` should contain one wheel and one sdist, both with the new version.

## 3. Test against `xuml-populate` before publishing

```bash
/Users/starr/SDEV/Environments/xuml-populate/bin/python -m pip install --force-reinstall dist/*.whl
```

Then populate a known system, such as `elevator`, with `popsystem`. For a major bump, pip will warn about
the pin; that is expected until step 5.

## 4. Commit and publish

Commit the `.xcm` / `mm_types.yaml` changes, `schema_version.txt`, and `packaging/xuml-metamodel/pyproject.toml`
(its version is rewritten by the build). Then, still in `packaging/xuml-metamodel`:

```bash
$VIRTUAL_ENV/bin/python -m twine upload dist/*
```

- **The upload is irreversible.** A version number can never be reused; if a release is wrong, bump again.
  An agent must get Leon's explicit go-ahead before running it.
- Always upload from this directory, so that `dist/*` cannot pick up the `make-xuml-repo` tool's own build.
- Credentials come from the `[pypi]` section of `~/.pypirc`.

Push the commit and bring `main` up to date. The `make-xuml-repo` tool bundles the same `.xcm` files, but it
only needs its own release if its users need the change.

## 5. Update `xuml-populate`

```bash
/Users/starr/SDEV/Environments/xuml-populate/bin/python -m pip install --upgrade xuml-metamodel
/Users/starr/SDEV/Environments/xuml-populate/bin/python -c "import xuml_metamodel as x; print(x.metamodel_version)"
```

- **Compatible release:** the existing pin already allows it. If `xuml-populate` comes to rely on the
  change, raise the lower bound in its `pyproject.toml` and release it.
- **Major release:** update the code that uses the changed tuples, move the pin (e.g. `>=2.0.0,<3.0.0`),
  and release `xuml-populate`.
