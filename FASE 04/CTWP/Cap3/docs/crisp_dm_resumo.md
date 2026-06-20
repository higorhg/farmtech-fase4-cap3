# Resumo CRISP-DM - Cap 3 Seeds

> Responsavel: Humberto (RM570536). Dataset: UCI Seeds, 210 amostras, 7 atributos fisicos e 3 classes.

## 1. Entendimento do negocio

Uma cooperativa precisa classificar graos de trigo das variedades Kama, Rosa e Canadian com mais consistencia. A automacao reduz erro humano, melhora padronizacao de lotes e apoia a tomada de decisao em recebimento, armazenamento e comercializacao.

## 2. Entendimento dos dados

O dataset Seeds possui 210 linhas e 7 atributos numericos: area, perimetro, compacidade, comprimento do nucleo, largura do nucleo, assimetria e comprimento do sulco. A variavel alvo e `variety`, com tres classes balanceadas. O conjunto e limpo e pequeno, adequado para comparacao de modelos supervisionados.

## 3. Preparacao dos dados

O notebook usa o CSV local quando disponivel e recorre ao arquivo oficial da
UCI quando necessario. A analise confirma ausencia de valores faltantes e
duplicados. Os dados sao separados em treino e teste com split 70/30
estratificado. Cada modelo usa `StandardScaler` dentro de um pipeline, o que
evita ajustar a escala com informacoes do teste.

## 4. Modelagem

Foram comparados cinco algoritmos: KNN, SVM, Random Forest, Naive Bayes e
Regressao Logistica. O Grid Search avaliou hiperparametros especificos para
cada algoritmo com validacao cruzada estratificada de cinco partes. O melhor
resultado final permaneceu o Random Forest inicial, com acuracia 0,9206 e F1
ponderado 0,9192.

## 5. Avaliacao

A avaliacao apresenta acuracia, precisao, recall, F1 e matriz de confusao para
todos os modelos antes e depois da otimizacao. Canadian foi classificada sem
erro pelo modelo final, Rosa teve apenas uma troca e Kama concentrou a maior
parte das confusoes. O Grid Search melhorou KNN e Regressao Logistica, mas
nenhuma configuracao otimizada superou o Random Forest inicial.

## 6. Implantacao

A entrega final fica consolidada no notebook
`notebooks/seeds_classification_RM571820.ipynb`. O arquivo contem o codigo,
os resultados e os graficos executados. Ele usa o dataset local quando
disponivel e tambem consegue carregar a fonte oficial da UCI.
