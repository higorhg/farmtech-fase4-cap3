# Reproduzir — Cap 3 Seeds

```bash
cd "FASE 04/CTWP/Cap3"
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python scripts/run_pipeline.py
```

## Artefato de entrega

- Notebook executado: `notebooks/seeds_classification_RM571820.ipynb`

## Sem internet

```bash
python scripts/run_pipeline.py --offline
```

Usa o CSV local em `data/seeds.csv`.
