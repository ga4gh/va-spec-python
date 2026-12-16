# AGENTS.md

## Project overview

This repository implements the GA4GH Variant Annotation Specification
(VA-Spec) as Python Pydantic models. This branch implements VA-Spec 1.0.1.
The `va-spec/1.1` branch implements VA-Spec 1.1.0. Use the specification
pinned in `submodules/va_spec` as the source of truth for the current branch.

## Setup

Use Python 3.12 for development. From the repository root, run these
commands for a fresh checkout (see [development setup](README.md#installing-for-development)).

```sh
git submodule update --init --recursive
make devready
source venv/3.12/bin/activate
pre-commit install
```

After switching branches, run `git submodule status --recursive`. A leading
`-` means a submodule is uninitialized. A leading `+` means its checkout
differs from the pinned commit. Check for local changes with
`git -C submodules/va_spec status --short` before updating an existing
checkout. Preserve local work and rerun the submodule update command above
to restore the pin when safe.

## Repository layout

The Python packages in [src/ga4gh/va_spec](src/ga4gh/va_spec) follow the
organization of the upstream specification in
[submodules/va_spec/schema](submodules/va_spec/schema). The `base` package
combines the core models and domain entities. Each guideline profile has
its own package.

| Python path under `src/ga4gh/va_spec/` | YAML under `submodules/va_spec/schema/va-spec/` |
| --- | --- |
| `base/core.py` | `base/va-core-source.yaml` |
| `base/domain_entities.py` | `base/domain-entities-source.yaml` |
| `aac_2017/models.py` | `aac-2017/profile-source.yaml` |
| `acmg_2015/models.py` | `acmg-2015/profile-source.yaml` |
| `ccv_2022/models.py` | `ccv-2022/profile-source.yaml` |

Start with each package's `__init__.py` for public exports. Guideline
models specialize the shared models in `base`.

- [base/enums.py](src/ga4gh/va_spec/base/enums.py) defines predicates,
  evidence strengths, classifications, and coding systems.
- [base/validators.py](src/ga4gh/va_spec/base/validators.py) provides
  `validate_mappable_concept` to check `primaryCoding.system` and
  `primaryCoding.code` against a profile's requirements.

`VASPEC_VERSION` in [`__init__.py`](src/ga4gh/va_spec/__init__.py) must match
the version in the `$id` of the pinned `base/json/Statement` schema.
The installed Python package has its own `__version__`.

VA-Spec builds on `ga4gh.core`, `ga4gh.vrs`, and `ga4gh.cat_vrs`. Check these
packages for existing types before defining new ones. See
[pyproject.toml](pyproject.toml) for the supported dependency versions.

## Specification sources

Use the pinned YAML to determine what a model represents and which fields
it allows. Treat `submodules/va_spec` as read-only. Change the pin only
when explicitly requested.

Under `submodules/va_spec/schema/va-spec/`, generated schemas live in
`base/json/` for shared models and `<guideline>/json/` for profiles.
Generated JSON Schema files have no `.json` extension. Use them to check
serialized data. See [upstream fixtures](submodules/va_spec/tests/fixtures)
for examples. The fixture tests select cases through
`submodules/va_spec/tests/test_definitions.yaml`.

## Model changes

- Compare the Python implementation with the pinned source YAML, generated
  JSON Schema, and upstream fixtures. If they disagree, explain the
  discrepancy and identify whether the fix belongs here or upstream.
- Preserve the field names and serialized structure defined by the
  specification. When changing a field or validator, check both input
  validation and serialized output against the pinned schema.
- Reuse an existing model when its meaning fits the data. If none fits,
  explain what this version supports and identify any change needed in
  the upstream VA-Spec repository.
- Follow neighboring models for field names, validation, and public exports.
  Keep code compatible with Python 3.10 and later as specified in
  `pyproject.toml`.
- Add or update regression tests in `tests/validation/test_va_spec_models.py`
  for model behavior changes. Cover valid and invalid inputs where applicable.

## Testing and linting

[test_va_spec_schema.py](tests/validation/test_va_spec_schema.py) checks
model coverage, field names, required fields, and descriptions against
the pinned schemas.

Run these commands from the repository root with the environment activated.

| Command | Purpose |
| --- | --- |
| `pytest tests/validation` | Check models, schemas, and fixtures |
| `make test` | Run the full suite |
| `ruff format --check` | Check formatting without editing files |
| `ruff check` | Check lint rules without editing files |
