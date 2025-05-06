## 🛠️ commit 1982e43

Foi feito o clone do repositório [Exemplo-Integra-o-Simples-KNN](https://github.com/adriell85/Exemplo-Integra-o-Simples-KNN) do tutor da disciplina [adriell85](https://github.com/adriell85)

Nesse primeiro momento, o projeto foi construído de forma direta: uma interface HTML simples interagia com um script Python único, back.py, que continha todo o código necessário para treinamento e visualização do modelo KNN.

📌 Características:

 * Código HTML servia apenas como visual.

 * O backend processava tudo junto, sem separações modulares.

 * As métricas e visualizações eram específicas apenas para o KNN.

🎯 Apesar de funcional, a estrutura não facilitava a expansão para novos modelos ou funcionalidades.

📁 Estrutura nesse momento:
```
JIFA-Trainer/
├── front.html
├── back.py
├── requirements.txt
└── readme.md
```