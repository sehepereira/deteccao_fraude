# Detecção de fraude em cartão de crédito

## O problema
Identificar transações fraudulentas em uma base em que só cerca de 0,17% são fraude.
Um modelo que responde sempre "não é fraude" tem acurácia acima de 99% e não encontra nenhuma fraude.
Por isso a avaliação olha a classe de fraude:

- **Recall:** quantas das fraudes reais foram encontradas;
- **Precisão:** quantos dos alertas eram mesmo fraude;
- **F1:** equilíbrio entre as duas.

## Dados
Lidos direto de https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv
(o arquivo não está no repositório).

## Preparação
- Remoção de linhas duplicadas;
- Log do valor (`np.log1p`) e hora relativa a partir de `Time`;
- Divisão estratificada em treino (60%), validação (20%) e teste (20%);
- `StandardScaler` dentro do Pipeline, ajustado só no treino.

## O que foi feito
Regressão logística (baseline), Random Forest, XGBoost, HistGradientBoosting e Naive Bayes;
undersampling, oversampling e SMOTE; variáveis de tempo; GridSearchCV por recall;
escolha do limiar na validação; importância das variáveis e SHAP.

## Minhas conclusões
Analisando os modelos todos geraram uma acuracia de 1.00, mas acabam gerando um valores de precisão e recal diferentes.

Valores principais.
Regressão
Precissão:0,86
Recall: 0,61
F1-score: 0,72

Random forest
Precissão:0,87
Recall: 0,75
F1-score: 0,81

XGBoost
Precissão:0,95
Recall: 0,75
F1-score: 0,84

Até esse ponto XGBoost é o que gera os valores vai adequados. 

Aqui estamos perdendo 1 em cada 4 fraudes. Então temos uma oportunidade de melhoria em que dependo da transação definimos qual o modo usar, para melhorar os dados. 

O que apresentou uma melhoria de 0.75 para 0.85 no recal, mas acabou gerando uma grande redução da precisão e do f1 como consequencia.

Decisão de modelos
Precissão:0,46
Recall: 0,82
F1-score: 0,59

Suponto as 142 fraudes no teste):

	            XGBoost  	Decisão de modelos
Fraudes pegas	 107             116
Alarmes falsos	  6              136

Tivemos 9 fraudes mais sendo pegas por 130 alarmes falsos é quase para cada nova transação 14 alarmes falsos.

Então o criterio de decisão ficaria a respeito do que seria mais prioritário, pegar mais fraudes mesmo que isso signifique ter mais alarmes falsos.

## O que mudei em relação ao roteiro do desafio
- Separei uma validação, para não escolher modelo e limiar olhando o teste;
- Dividi os dados antes de padronizar, para evitar vazamento;
- Removi duplicadas;
- Comparei o limiar 0,3 com outros e escolhi pelo F2;
- Testei reamostragem, variáveis de tempo e modelos extras.

## Limitações
- `V1` a `V28` são anônimas: o SHAP mostra quais pesaram, mas não o que significam;
- A base cobre um período curto e não identifica o cartão;
- A divisão é aleatória; em produção, o ideal é testar em um período posterior ao do treino.

## Como executar
Abra `deteccao_fraude.ipynb` no Google Colab e use **Ambiente de execução > Executar tudo**.
