## 🧬 commit 8c4234f

💥 Neste commit, o modelo K-Means, de aprendizado não supervisionado, foi adicionado com sucesso ao sistema.

🧪 O que foi feito:

* Criado kmeans_model.py com toda a lógica do modelo.

* Calculadas métricas específicas para clustering:

     *  Silhouette Score: mede o quão bem cada ponto está agrupado.

     *  Indice de Calinski-Harabasz: avalia dispersão intra/inter-cluster.

     *  Índice de Davies-Bouldin: mede a semelhança entre clusters.

*  O frontend foi adaptado para exibir essas métricas dinamicamente com base no modelo selecionado.

*  Visualização gráfica com os centros dos clusters foi implementada.

🧠 Agora o Jifa Trainer já suportava modelos supervisionados (KNN) e não supervisionados (K-Means).

📁 Estrutura nesse momento:
```
JIFA-Trainer/
├── models/
│   ├── knn_model.py
│   └── kmeans_model.py
├── templates/
│   ├── front.html
│   └── home.html
├── static/
│   ├── style.css
│   ├── script.js
│   └── logo.png
├── back.py
├── requirements.txt
└── readme.md
```