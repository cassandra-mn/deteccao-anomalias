# Detecção de fraude em transações de cartão

## 1. Problema e avaliação

Este projeto detecta transações fraudulentas usando a base pública de cartão de crédito do TensorFlow. A fraude representa aproximadamente 0,17% das transações. Por isso, a acurácia pode enganar: um modelo que classifica tudo como normal teria acurácia muito alta, mas recall zero para fraudes.

As métricas principais são calculadas para a classe 1: precisão, recall e F1. O recall mostra quantas fraudes reais foram encontradas; a precisão mostra quantas marcações de fraude estavam corretas; e o F1 equilibra as duas medidas.

## 2. Preparação dos dados

O notebook carrega o CSV diretamente pela URL oficial, sem versionar o arquivo no repositório. Foi criada a variável `Amount_log` com `np.log1p`. Os dados são separados em treino e teste com `stratify=y`, preservando a proporção de fraudes. A padronização é aplicada dentro de um `Pipeline` para evitar vazamento entre treino e teste.

## 3. Modelos e resultados

Foram comparados Regressão Logística (LR), Random Forest (RF), XGBoost e o melhor modelo encontrado pelo `GridSearchCV`. A tabela final do notebook apresenta precisão, recall e F1 da classe 1 para cada modelo. O grid usa recall como métrica de seleção, pois perder uma fraude é especialmente relevante neste problema.

## 4. Limiar e explicabilidade

Além do limiar padrão de 0,5, foi testado o limiar de 0,3 para aumentar a sensibilidade do detector. A escolha deve considerar o equilíbrio entre recall e precisão observado na tabela. A importância das variáveis e o SHAP ajudam a entender quais atributos contribuíram para as decisões; o gráfico local mostra o que pesou em uma transação específica.

## 5. O que mudou em relação à Expert

Além do fluxo apresentado nas aulas, este projeto organiza os modelos em uma comparação única, seleciona hiperparâmetros pelo recall com `GridSearchCV`, registra a tabela de métricas da classe 1 e inclui uma explicação local com SHAP. O dataset continua sendo lido pela URL, sem ser incluído no repositório.

## Como executar

Instale as dependências de `requirements.txt` e execute todas as células de `deteccao_anomalias.ipynb` em ordem. O notebook baixa a base pela URL e gera as tabelas e gráficos utilizados neste README.
