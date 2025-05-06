## 🧹 commit aec331c

🔍 O que é o Jinja2?
Jinja2 é um mecanismo que permite integrar variáveis e estruturas de controle (como if, for, etc.) diretamente em arquivos HTML. Assim, o servidor pode enviar informações ao front-end de maneira mais limpa e poderosa.

✅ Vantagens:

* Separação entre lógica (Python) e apresentação (HTML).

* Facilita o reaproveitamento de partes da página (headers, footers, etc.).

* Torna a interface mais dinâmica, reagindo às mudanças do backend.

A estrutura começou a se tornar mais modular, preparando o terreno para múltiplos modelos e páginas diferentes.

📁 Estrutura nesse momento:
```
JIFA-Trainer/
├── templates/
│   └── front.html
├── static/
│   ├── style.css
│   └── script.js
├── back.py
├── requirements.txt
└── readme.md
```