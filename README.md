# Computational modelling of hysteresis in the central nervous system: structural change and the conditions for reversal of a dysfunctional state

Final year undergraduate project (Computing). The project extends the published
model of Mizrachi et al. (2023) with structural variables representing chronic-stress-induced changes in the hippocampus, prefrontal cortex, and amygdala.

**Status:** Project setup.

## Project structure

| Folder | Purpose |
|---|---|
| `src/` | Model code: original, extended, hysteresis sweeps, utilities |
| `app/` | Streamlit interactive application |
| `notebooks/` | Exploration and figure reproduction |
| `results/` | Saved figures and small outputs |
| `docs/` | Equation notes, meeting notes, literature notes |
| `tests/` | Sanity checks |

## Documentation

- [Equation notes](docs/equation_notes.md)
- [Meeting notes](docs/meeting_notes.md)

## Setup

```bash
python -m venv venv
venv\Scripts\activate        # Windows
pip install -r requirements.txt

```
## Reference
Mizrachi, B.R., et al. (2023). *Major depressive disorder and bistability in an HPA-CNS toggle switch*. PLOS Computational Biology, 19(12), e1011645. [https://doi.org/10.1371/journal.pcbi.1011645](https://doi.org/10.1371/journal.pcbi.1011645)