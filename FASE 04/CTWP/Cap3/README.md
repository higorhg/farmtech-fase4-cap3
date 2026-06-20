# FASE 04 / CTWP / Cap 3 — Classificação de Grãos (CRISP-DM)

**Turma:** 1TIAOA · **Grupo:** 32 · **Prazo:** 19/06/2026

| Integrante | RM | Parte |
|------------|-----|-------|
| Higor Henrique Garcia | 571820 | Modelagem, otimização, repositório |
| Igor | 572822 | EDA e visualizações |
| Humberto | 570536 | Notebook consolidado e interpretação |

## Objetivo

Aplicar CRISP-DM para classificar variedades de trigo (Kama, Rosa, Canadian) a partir de sete medidas geométricas do [Seeds Dataset](https://archive.ics.uci.edu/dataset/236/seeds).

## Estrutura

```text
Cap3/
├── notebooks/seeds_classification_RM571820.ipynb   # entrega principal
├── data/seeds.csv
├── figures/              # gráficos EDA
├── models/               # métricas e melhor classificador
├── ml/classify.py        # pipeline de classificação
├── scripts/              # download, EDA e pipeline
├── docs/                 # insights + resumo CRISP-DM
├── requirements.txt
└── REPRODUCE.md
```

## Execução

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python scripts/run_pipeline.py
```

Abrir o notebook em Jupyter ou Colab a partir desta pasta (`Cap3` como diretório de trabalho).

## Resultados

| Métrica | Valor |
|---------|------:|
| Melhor modelo | Random Forest (inicial) |
| Acurácia (teste 30%) | 0,9206 |
| F1 ponderado | 0,9192 |

Algoritmos comparados: KNN, SVM, Random Forest, Naive Bayes, Regressão Logística. Grid Search com validação cruzada estratificada (5 folds) em todos os modelos.
