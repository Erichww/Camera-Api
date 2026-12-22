# 📷 Scanner de Texto (OCR) com Câmera

Aplicação web que utiliza a câmera do dispositivo para capturar imagens e extrair textos diretamente no navegador utilizando reconhecimento óptico de caracteres (OCR) com a biblioteca **Tesseract.js**.

## 🚀 Tecnologias Utilizadas

* **HTML5** (estrutura semântica, `<video>` e `<canvas>`)
* **CSS3** (estilização da interface)
* **JavaScript** (manipulação do DOM e acesso à câmera)
* **[Tesseract.js](https://tesseract.projectnaptha.com/)** (v4.0.2) — Biblioteca de OCR para leitura e extração de texto

## ✨ Funcionalidades

* Acesso à câmera do navegador em tempo real (`video` com `autoplay` e `playsinline`).
* Captura do frame da câmera via `<canvas>`.
* Extração e exibição do texto identificado na tela através do botão **Capturar texto**.

## 📂 Estrutura do Projeto

```text
Camera-Api/
├── index.html
└── src/
    ├── css/
    │   └── estilo.css
    └── js/
        └── script.js
