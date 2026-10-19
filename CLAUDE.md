# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`rematch2` is a set of custom [spaCy](https://spacy.io) pipeline components for rule-based, multilingual information extraction (IE) from archaeological texts: year spans, named periods (Perio.do), controlled-vocabulary terms (Getty AAT, FISH) and place names (GeoNames). The root-level `ATRIUM_*` / `ARIADNE_*` scripts and notebooks are project-specific applications built on the `components` package. `.old/` holds retired code.

## Setup

Requires Python 3.12+. Dependencies live in a local virtualenv at `.venv/` (git-ignored):

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python -m spacy download en_core_web_sm      # plus other *_core_news_sm models for other languages
git submodule update --init                  # atrium_text_extraction (PDF -> JSON), needed by ATRIUM_T4_1_2_IE.py
```

`.devcontainer/postCreateCommand.sh` lists every spaCy model the tests need (de, en, es, fr, it, nl, nb, sv, pl).

## Commands

The commands below assume the venv is active. Shell state doesn't persist between Claude Code Bash calls, so call the venv interpreter directly instead (e.g. `.venv/bin/python -m unittest ...`). Outside the venv there may be no bare `python` on PATH, and system `python3` lacks the project's packages.

Tests use `unittest` (not pytest) and must be run from the repo root so `components` is importable:

```bash
python -m unittest discover -v -s ./tests -p "test_*.py"                    # all tests
python -m unittest tests.test_yearspan_ruler                                 # one file
python -m unittest tests.test_yearspan_ruler.TestYearSpanRuler.test_YearSpanRulerEN   # one test
```

Known pre-existing failures: `tests/test_vocabulary_ruler.py` uses factories (`aat_activities_ruler`, `fish_archsciences_ruler`) that no longer exist outside `.old/`. Non-English yearspan tests fail unless that language's spaCy model is installed.

Most component modules have an `if __name__ == "__main__":` self-test. Run them as modules from the repo root (relative imports break otherwise):

```bash
python -m components.YearSpanRuler
```

Main ATRIUM T4.1.2 IE script (inputs PDF/TXT/JSON, outputs json/csv/txt/pdf). See `ATRIUM_T4_1_2_IE.md`:

```bash
python ./ATRIUM_T4_1_2_IE.py -i ./path/to/files -p "*.pdf" -f "json,csv" [-o outdir] [-c scorer_config.json]
```

There is no linter or build configuration.

## Architecture

**Components register themselves as spaCy factories on import.** Each module in `components/` decorates a factory with `@Language.factory("<name>")`, so `import components` (or `from components import X`) must happen before `nlp.add_pipe("<name>")`. `components/__init__.py` imports every factory, which is why you'll see imports that look unused.

**Language-specific factories.** Temporal rulers (yearspan, dateprefix, datesuffix, dateseparator, ordinal, monthname, seasonname, dayname) register an extra factory per language class (`@English.factory`, `@German.factory`, …). spaCy picks the one matching the loaded pipeline's language, and that factory passes in the right pattern list. Pattern lists are Python modules in `components/spacypatterns/` named `patterns_{lang}_{ENTITYTYPE}.py`, re-exported through that package's `__init__.py`. A new language or entity type needs a new pattern module, an export in `spacypatterns/__init__.py`, and a language factory in the ruler module. Czech (`cs`) is approximated with the Polish model; Norwegian `no` maps to `nb_core_news_sm` (see `Util.load_pipeline_for_language`).

**All rulers write to `doc.spans["rematch"]`** (`Util.DEFAULT_SPANS_KEY`), not `doc.ents`. Pipelines are loaded with spaCy's built-in `ner` disabled.

**`BaseRuler` (subclass of spaCy `SpanRuler`)** is the base for every ruler. `BaseRuler.normalize_patterns` turns vocabulary entries `{id, label, pattern}` into spaCy token patterns. A string `pattern` is tokenised by running it through the live `nlp` pipeline. It then builds `LEMMA IN [case variants]` or `LOWER` matches, applies the POS restriction only to single-word terms, and adds hyphen/no-hyphen variants. A list `pattern` is passed through unchanged.

**`YearSpanRuler` composes helper rulers.** On init it adds ordinal/dateprefix/datesuffix/dateseparator/monthname/seasonname rulers to the pipeline if missing. Its patterns match on those helpers' span labels, and afterwards it filters the helper spans out of `doc.spans`.

**Vocabulary-driven rulers.** `VocabularyRuler` takes `patt_list` plus `supp_list` (extra terms) and `stop_list` (IDs to exclude). `PeriodoRuler` and `GeoNamesRuler` specialise it. `PeriodoData` reads `components/periodo-cache.json` and only downloads from data.perio.do when that cache is missing. GeoNames data comes from `components/vocabularies/`. Vocabulary JSON files in the root `vocabularies/` are date-stamped snapshots (`patterns_<SOURCE>_<YYYYMMDD>.json`).

**Post-processing components.** `child_span_remover` drops spans nested inside longer ones. `span_scorer` adds custom `Span._.*` attributes (`score`, `score_explain`, `sec_score`, `sections`, `context`, …) from section location and proximity to significance/negation terms. `DocSummary` turns a processed `Doc` into the JSON/text/CSV/HTML reports.

**ATRIUM T4.1.2 pipeline.** `ATRIUM_T4_1_2_IE_pipeline.create_configured_pipeline` builds the full pipeline: text_normalizer → custom attribute_ruler → yearspan → periodo (`p0kh9ds`, Historic England) → three FISH vocabulary rulers → child_span_remover → span_scorer. It is wrapped in `@run_once` (root `decorators.py`), which caches the **first** result and ignores the arguments of later calls, so a different config within the same process is silently ignored. Per-document `sections` are set by mutating the `span_scorer` pipe (`ATRIUM_T4_1_2_IE.run_pipeline`). The results-viewer notebook can export scorer config as JSON (e.g. `config_*.json`) for the `-c` option.

**Galaxy tool wrappers** (`Galaxy_Tools/`). Each tool directory symlinks `components`, `vocabularies`, the pipeline module and `decorators.py` from the repo root, so edits to those affect the Galaxy tools too. The Galaxy tool XML declares its own pinned dependency versions, separate from `requirements.txt`. Tests in the XML compare against `test-data/` with zero allowed diff lines and are run with planemo, so a change to pipeline output means regenerating `test-data/output_sample`.
