# Insights - Classificacao de graos Seeds

> Responsavel: Humberto (RM570536). Resultados consolidados a partir da
> execucao completa do notebook final.

## Melhor modelo

- **Modelo escolhido:** Random Forest inicial.
- **F1 / acuracia:** F1 ponderado 0,9192 e acuracia 0,9206.
- **Por que venceu:** o Random Forest combina varias arvores de decisao e
  captura relacoes nao lineares entre as medidas fisicas dos graos. Nenhuma
  configuracao otimizada superou seu F1 inicial no conjunto de teste.

## Comparacao e otimizacao

Foram avaliados KNN, SVM, Random Forest, Naive Bayes e Regressao Logistica.
O Grid Search usou validacao cruzada estratificada com cinco partes e grades
especificas para todos os modelos. A otimizacao melhorou KNN de 0,8713 para
0,8881 e Regressao Logistica de 0,8543 para 0,8884. Naive Bayes permaneceu em
0,8251. SVM e Random Forest tiveram pequenas reducoes no F1 do teste.

O resultado confirma que otimizar hiperparametros nao garante melhora fora
das particoes usadas na busca, especialmente em um conjunto com apenas 210
amostras.

## Contexto cooperativa

A classificacao automatica ajuda cooperativas de pequeno porte a reduzir o
tempo de triagem e a variacao da avaliacao humana. Em vez de depender apenas
de avaliacao visual, o fluxo usa medidas fisicas padronizadas para sugerir a
classe mais provavel. Isso apoia padronizacao de lotes, rastreabilidade e
decisao comercial.

## Leitura da matriz de confusao

O modelo classificou corretamente todas as 21 amostras Canadian do conjunto
de teste. Entre as 21 amostras Kama, 17 foram classificadas corretamente,
uma foi prevista como Rosa e tres como Canadian. A classe Rosa teve 20
acertos e uma troca para Kama. A sobreposicao entre Kama e Canadian concentra
o principal risco operacional.

## Limitacoes

- O dataset tem 210 amostras, o que e adequado para estudo academico, mas pequeno para uma operacao real.
- As classes sao baseadas em atributos fisicos ja estruturados; em campo, a coleta pode ter ruido de equipamento, umidade, impurezas ou graos quebrados.
- A avaliacao final usa uma unica divisao estratificada 70/30. Repetir a
  avaliacao com diferentes sementes ajudaria a estimar a estabilidade.

## Proximos passos

- Coletar novas amostras locais da cooperativa e comparar com o dataset UCI.
- Usar validacao cruzada repetida ou teste externo para medir a variacao das
  metricas.
- Registrar lote, safra e origem do grao para enriquecer futuras analises.
- Transformar o notebook em uma rotina simples de classificacao para uso operacional.
