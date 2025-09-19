

# 👩‍🏫 Instalação do React com Vite + SWC + Tailwind CSS (JavaScript)

Este é um passo a passo **completo e simplificado** para configurar um projeto moderno com:

* ✅ **React** (para criar interfaces)
* ⚡ **Vite** (para rodar o projeto rapidamente)
* 🎨 **Tailwind CSS** (para estilizar com classes)

---


## 📦 PASSO 1 — Criar o projeto com Vite + React + SWC

No terminal do seu vscode, **após ter criado o seu repositório**, digite:

```bash
npm create vite@latest . -- --template react-swc
```

---

## 📥 PASSO 2 — Instale as dependências do projeto

No terminal, execute o comando:

```bash
npm install
```

---

## 🎨 PASSO 3 — Instalar o Tailwind CSS

Ainda dentro da pasta do projeto, execute:

```bash
npm install tailwindcss @tailwindcss/vite
```

👉 Isso vai criar dois arquivos:

* `tailwind.config.js`
* `postcss.config.js`

---

## ⚙️ PASSO 4 — Configurar o Tailwind

### 1. Abra o arquivo `tailwind.config.js`

Substitua o conteúdo por:

```js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react-swc";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [react(), tailwindcss()],
});
```

---

### 2. Inclua o import do tailwind

No arquivo index.css, inclua esse import na primeira linha

```
@import "tailwindcss";
```

---

### 3. Verifique seu Main.jsx

Abra o arquivo `src/main.jsx` e adicione esta linha logo no topo:

```js
import './index.css';
```

Seu `main.jsx` deve ficar assim:

```js
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';
import './index.css'; // 👈 Aqui é onde o Tailwind entra

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

---

## ✅ PASSO 6 — Testar se o Tailwind está funcionando

Abra o arquivo `src/App.jsx` e troque o conteúdo por:

```jsx
function App() {
  return (
    <div className="min-h-screen flex items-center justify-center bg-purple-700">
      <h1 className="text-8xl font-extrabold text-white">
        BYTES<span className="text-teal-500">4</span>FUTURE
      </h1>
    </div>
  );
}

export default App;
```

---

## ▶️ PASSO 7 — Rodar o projeto

No terminal, execute:

```bash
npm run dev
```

E depois, abra o navegador em:

```
http://localhost:5173
```

Se você vir a mensagem estilizada, **está tudo funcionando!**

---

## 📁 Estrutura final do projeto

```
meu-app/
├── index.html
├── package.json
├── postcss.config.js
├── tailwind.config.js
├── vite.config.js
├── node_modules/
└── src/
    ├── App.jsx
    ├── main.jsx
    └── index.css
```

---

## 🎓 Dica para alunos

Se estiver usando o **VS Code**, instale a extensão:

* **Tailwind CSS IntelliSense** — para sugestões de classes do Tailwind

---

## ✅ Conclusão

Agora você tem um projeto completo com:

* React ⚛️
* Vite ⚡
* Tailwind CSS 🎨
Tudo pronto para começar a criar interfaces modernas de forma rápida e estilosa!
