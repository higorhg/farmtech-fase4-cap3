# FarmTech Solutions — Fase 4 Cap 3 (IR ALÉM)

> **FIAP IA 2026/1 — 1TIAOA — Grupo 32**  
> Classificação de grãos de trigo (Seeds UCI) com CRISP-DM e Scikit-learn.

| Integrante | RM |
|------------|-----|
| Higor Henrique Garcia | 571820 |
| Igor | 572822 |
| Humberto | 570536 |

## Entrega

Conteúdo da atividade organizado conforme orientação do portal:

**[`FASE 04/CTWP/Cap3/`](FASE%2004/CTWP/Cap3/)**

| Artefato principal | Caminho |
|--------------------|---------|
| Notebook executado | [`FASE 04/CTWP/Cap3/notebooks/seeds_classification_RM571820.ipynb`](FASE%2004/CTWP/Cap3/notebooks/seeds_classification_RM571820.ipynb) |
| Dataset | `FASE 04/CTWP/Cap3/data/seeds.csv` |
| Insights e resumo CRISP-DM | `FASE 04/CTWP/Cap3/docs/` |

## Reprodução rápida

```bash
cd "FASE 04/CTWP/Cap3"
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python scripts/run_pipeline.py
```

Detalhes em [`FASE 04/CTWP/Cap3/REPRODUCE.md`](FASE%2004/CTWP/Cap3/REPRODUCE.md).

## Resultado

- **Melhor modelo:** Random Forest (inicial)
- **Acurácia no teste:** 0,9206 | **F1 ponderado:** 0,9192
- Cinco classificadores comparados + Grid Search em todos os modelos

Dataset oficial: [Seeds — UCI ML Repository](https://archive.ics.uci.edu/dataset/236/seeds)
