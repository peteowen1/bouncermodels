# CLAUDE.md

Pre-trained ML models for cricket analytics, served via GitHub releases with local caching.

## Docs

Git workflow (branch, PR-to-main) is in the global and parent CLAUDE.md, not restated here. Verse-level docs (reviews, plans, decision log, work queue) live in the parent's `bouncerverse/docs/` — start at `../docs/HOME.md`.

## Package Overview

**bouncermodels** provides pre-trained models for the bouncer R package. Minimal package (3 R files) — no data processing logic, just model loading and caching.

## Architecture

### R Code (3 files)
- `R/load_model.R`: the model loaders and cache helpers, `load_bouncer_model()`, `list_available_models()`, `check_model_cache()`, `clear_model_cache()` (`versebus.R` also exports)
- `R/bouncermodels-package.R` — Package docs
- `R/versebus.R` — Vendored, canonical copy is `torpverse/torp/R/versebus.R`; `test-versebus-sync.R` pins only the shared function block (`SHARED_VERSEBUS_FUNCTIONS`) to it, compared function by function, not the whole file — never hand-edit those functions, sync them from torp instead. Two constants, `VB_TRUE_SIZE_TIMEOUT_SECS` and `VB_ASSET_CONFIRMED_ABSENT`, are defined locally at the top of the file (torp keeps them in `constants_data.R`); their values must match torp's

### Model Categories

| Release Tag | Models | Format | Source |
|-------------|--------|--------|--------|
| `ball-outcome` | agnostic_outcome_{t20,odi,test}, full_outcome_{t20,odi,test} | .ubj | bouncer pipeline steps 2, 7 |
| `prediction` | {t20,odi,test}_prediction_model, {t20,odi,test}_margin_model, ipl_prediction_model, {t20,odi,test}_prediction_features.rds (feature lists, published by `data-raw/upload_models.R` but not loadable via `load_bouncer_model()`) | .ubj (plus the .rds feature lists) | bouncer pipeline step 9 |
| `in-match` | {t20,odi}_stage{1,2}_results, {t20,odi}_innings1_results, test_stage1_results, test_winprob_v3_results | .rds (bundle: `$model` + `$feature_cols`, not a bare model — bouncerverse#81/D-P54) | bouncer pipeline step 12 |

### Caching

Models cache to `tools::R_user_dir("bouncermodels", "cache")/models/`. Use `force_download = TRUE` to bypass cache.

### Uploading Models

After retraining models in the bouncer pipeline, publish one tag at a time. `data-raw/upload_models.R` publishes ALL three tags unless `TAGS` is set before sourcing it (running it with `Rscript` never sets `TAGS`), and the three families are on different vintages:
```r
TAGS <- "ball-outcome"   # or "prediction" / "in-match"
source("data-raw/upload_models.R")
```
It reads local files from `MODELS_DIR` (`C:/dev/bouncerverse/bouncerdata/models`), and `vb_publish()` updates `bus_manifest.json` for each tag. Diff the local files against the published ones first: on 2026-11-09 the local agnostic models differed from the published ones, so the full ODI model was published alone with `vb_publish(carry_forward = TRUE)` instead (see `bouncerverse/docs/NEXT-STEPS.md`).

## Related Projects

Part of the bouncerverse ecosystem. See `C:\dev\bouncerverse\CLAUDE.md` for the monorepo overview. Mirrors the torpmodels pattern from torpverse. For full ecosystem: `C:\dev\ECOSYSTEM.md`
