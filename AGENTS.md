# Repository Guidelines

## Project Structure & Module Organization
Core training code lives in `mcn/`, including `train.py`, `evaluate.py`, `diagnosis.py`, `revision.py`, and the MCN architecture in `model.py`, with dataset helpers in `polyvore_dataset.py` and `utils.py`. The `data/` folder ships Polyvore-T splits; create or symlink an `image/` directory alongside it before running any scripts. Baseline implementations used for comparison reside in `baselines/`. Demo assets are under `app/`, which powers the Dash interface—follow `app/README.md` when synchronizing weights or layout changes. Generated figures and experiment artifacts belong in `exp/`.

## Build, Test, and Development Commands
Create an isolated environment with `python3 -m venv .venv && source .venv/bin/activate`, then install dependencies via `pip install -r requirements.txt` (or `modern-requirements.txt` when targeting the CUDA 11 stack). Train the MCN with `cd mcn && python train.py --comment pilot_run`, which logs under `log/` and saves checkpoints suffixed by the comment. Evaluate a checkpoint through `cd mcn && python evaluate.py --checkpoint checkpoints/best_auc.pth` to report AUC and FITB on the held-out splits. Use `python diagnosis.py --checkpoint checkpoints/best_auc.pth` for compatibility diagnostics and `python revision.py --checkpoint checkpoints/best_auc.pth` to auto-revise outfits for qualitative review.

## Coding Style & Naming Conventions
Follow PEP 8 with 4-space indentation and snake_case for variables and functions; keep module-level constants in UPPER_SNAKE_CASE. Models should inherit from `nn.Module`, maintain pure forward passes, and batch tensor ops with torch utilities. Group imports by standard library, third-party, then local modules, mirroring existing files. Prefer descriptive log labels via `config_logging(comment)` and reuse helpers from `utils.py` or `polyvore_dataset.py` instead of ad-hoc scripts.

## Testing Guidelines
There is no automated test harness; validate changes by running `python evaluate.py --checkpoint <path>` against validation and test splits and tracking AUC drift. For data or visualization adjustments, run `python diagnosis.py --checkpoint <path>` to confirm the gradient-based explanations render without warnings. Document sample metrics or generated plots in your PR to anchor reviewer expectations.

## Commit & Pull Request Guidelines
Commits use short, imperative summaries (e.g., `Fix bug in dash app`) and should bundle related changes only. Rebase or squash fixups so each commit remains reviewable. Pull requests must outline motivation, list touched scripts or configs, attach updated metrics or screenshots for the Dash app, and link to any tracked issues. Call out dataset or checkpoint prerequisites so reviewers can reproduce your runs quickly.
