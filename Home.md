# 🧠 Jifa Trainer — Evolução do Projeto
## 📝 Resumo do Projeto

O **Jifa Trainer** é uma aplicação web desenvolvida para treinar e testar algoritmos de Aprendizagem de Máquina (Machine Learning) de forma simples e interativa. O projeto busca oferecer uma plataforma educacional e demonstrativa, permitindo que usuários visualizem resultados, entendam métricas e comparem diferentes modelos de aprendizado de máquina. Atualmente, o sistema suporta modelos como **KNN** (K-Nearest Neighbors) e **K-Means**, com possibilidade de expansão para outros algoritmos.

## K-Nearest Neighbors (KNN)
O KNN é um algoritmo de classificação e regressão que funciona de maneira bastante intuitiva.

_**Imagine que**_
 
Imagine que você está em uma festa e quer saber se vai gostar de uma determinada música. Você olha para as 5 pessoas mais parecidas com você (seus "vizinhos mais próximos") e vê do que elas gostam. Se 4 delas gostam da música e apenas 1 não gosta, você provavelmente também vai gostar.

**Como funciona:**

1. Mantém todos os exemplos de treinamento armazenados
1. Quando recebe um novo dado, calcula a distância deste para todos os exemplos conhecidos
1. Seleciona os K exemplos mais próximos (vizinhos)
1. Usa a maioria (classificação) ou média (regressão) dos valores desses vizinhos como resposta

**Finalidade do Algoritmo:**

* Classificação: A qual classe um novo exemplo pertence? (ex: Este email é spam ou não?)
* Regressão: Qual valor numérico devemos prever? (ex: Qual será o preço desta casa?)
* Recomendação: Quais itens são similares a este? (ex: Clientes que compraram isto também compraram...)
* Detecção de anomalias: Este ponto está muito distante dos outros (é uma anomalia)?

## K-Means
O K-Means é um algoritmo de agrupamento (clustering). 


_**Imagine que**_

Você tem um monte de bolinhas coloridas espalhadas no chão e quer organizá-las em K grupos. Você escolhe K pontos aleatórios como centros iniciais e vai ajustando esses centros até que cada bolinha pertença ao grupo do centro mais próximo.

**Como funciona:**

1. Escolhe K pontos aleatórios como centros iniciais
1. Atribui cada ponto ao centro mais próximo, formando K grupos
1. Recalcula os centros como a média dos pontos de cada grupo
1. Repete os passos 2 e 3 até convergir (pouca ou nenhuma mudança)

**Finalidade do Algoritmo:**

* Segmentação: Quais os grupos naturais presentes nos dados? (ex: Segmentos de clientes)
* Redução de dimensionalidade: Como representar os dados de forma mais compacta?
* Detecção de padrões: Quais padrões emergem naturalmente dos dados?
* Compressão de imagem: Como representar uma imagem com menos cores?
* Análise de mercado: Como dividir regiões ou produtos em grupos similares?


