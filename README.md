# 💰 DT Money
**Controle financeiro pessoal feito com React, TypeScript e muito carinho.**

![Badge](https://img.shields.io/badge/react-19-61DAFB?logo=react)
![Badge](https://img.shields.io/badge/vite-7-646CFF?logo=vite)
![Badge](https://img.shields.io/badge/typescript-5-3178C6?logo=typescript)
![Badge](https://img.shields.io/badge/styled--components-🚀-DB7093)

---

## 📖 Sobre o projeto

O **DT Money** é uma aplicação web para acompanhar suas finanças pessoais de forma simples e rápida.
Com ela você pode registrar entradas e saídas, visualizar um resumo atualizado e pesquisar transações específicas — tudo com uma interface limpa e responsiva.

A aplicação foi construída para desenvolvimento rápido usando Vite e TypeScript, com formulários validados via Zod e estilização dinâmica com Styled Components.
O back-end é simulado localmente com `json-server`, permitindo testar todas as funcionalidades sem depender de uma API externa.

---

## ⚙️ Como funciona (resumo)

1. **Dashboard** – Ao abrir, você vê três cards com o total de entradas, saídas e o saldo atual.
2. **Lista de transações** – Abaixo dos cards, todas as movimentações são exibidas em ordem decrescente por data.
3. **Busca** – Um campo de pesquisa filtra as transações pelo título em tempo real.
4. **Nova transação** – Um modal permite cadastrar uma transação informando descrição, valor, categoria e tipo (entrada/saída). Os dados são validados antes de serem enviados para a API mock.
5. **Persistência** – Os dados ficam salvos no arquivo `db.json` (servido pelo json-server), simulando um banco de dados.

---

## 🧱 Tecnologias

| Camada             | Tecnologia                                                                  |
| ------------------ | --------------------------------------------------------------------------- |
| Build & dev server | [Vite 7](https://vitejs.dev)                                                |
| Linguagem          | [TypeScript 5](https://www.typescriptlang.org)                              |
| UI library         | [React 19](https://react.dev)                                               |
| Estilização        | [Styled Components](https://styled-components.com)                          |
| Requisições HTTP   | [Axios](https://axios-http.com)                                             |
| Formulários        | [React Hook Form](https://react-hook-form.com) + [Zod](https://zod.dev)    |
| Mock API           | [json-server](https://github.com/typicode/json-server) (porta 3333)        |

---

## 🔧 Pré‑requisitos

- **Node.js** 18 ou superior
- **npm** 9 ou superior

---

## 🚀 Instalação e execução

1. Clone o repositório e acesse a pasta:

```bash
git clone https://github.com/seu-usuario/dt-money.git
cd dt-money
```

2. Instale as dependências:

```bash
npm install
```

3. Inicie o servidor de desenvolvimento e a API mock:

```bash
# Terminal 1 – API mock (porta 3333)
npm run dev:server

# Terminal 2 – Aplicação React (porta 5173)
npm run dev
```

Acesse `http://localhost:5173` no navegador.

---

## 📦 Scripts disponíveis

| Comando              | Descrição                                              |
| -------------------- | ------------------------------------------------------ |
| `npm run dev`        | Sobe o Vite com HMR para desenvolvimento               |
| `npm run dev:server` | Inicia o json-server no arquivo db.json (porta 3333)   |
| `npm run build`      | Gera a versão de produção em `dist/`                   |
| `npm run preview`    | Previsualiza o build de produção localmente            |
| `npm run lint`       | Executa o ESLint em todo o projeto                     |
| `npm run lint:fix`   | Corrige automaticamente problemas de lint              |

---

## 🌍 Variáveis de ambiente

Crie um arquivo `.env` na raiz (ou copie de `.env.example`) se precisar alterar a URL da API:

```env
VITE_API_URL=http://localhost:3333
```

> ⚠️ **Importante:** Nunca comite valores reais no repositório. O arquivo `.env` já está no `.gitignore`.

---

## 📁 Estrutura de pastas (simplificada)

```
src/
├── assets/          # Ícones e imagens
├── components/      # Componentes reutilizáveis (Summary, Transaction, etc.)
├── hooks/           # Custom hooks (useTransactions, etc.)
├── pages/           # Páginas da aplicação
├── services/        # Axios config e chamadas à API
├── styles/          # Temas globais e estilos base
├── utils/           # Funções utilitárias (formatadores, etc.)
├── App.tsx
└── main.tsx
```

-------------------------------------------------------------------------------------------------------------------------------------------------------------------
# DT Money (PT-BR)

Descrição
- Aplicação React para controle financeiro, construída com Vite e TypeScript.
- Pronta para desenvolvimento rápido, lint configurado e API mock opcional.

Tecnologias
- React 19, Vite 7, TypeScript 5, Styled Components, Axios, React Hook Form, Zod.

Requisitos
- Node.js 18+ e npm 9+.

Instalação
- Instale as dependências:

```bash
npm install
```

Scripts
- Desenvolvimento (Vite):

```bash
npm run dev
```

- API Mock (json-server na porta 3333):

```bash
npm run dev:server
```

- Build de produção:

```bash
npm run build
```

- Preview do build:

```bash
npm run preview
```

- Lint e correções:

```bash
npm run lint
npm run lint:fix
```

Variáveis de ambiente
- Se necessário, crie .env e .env.example com placeholders. Não inclua valores reais no versionamento.

## Referência do Template Vite (PT-BR)

Este template fornece uma configuração mínima para fazer o React funcionar no Vite com HMR e algumas regras do ESLint.

Atualmente, dois plugins oficiais estão disponíveis:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) usa [Babel](https://babeljs.io/) (ou [oxc](https://oxc.rs) quando usado em [rolldown-vite](https://vite.dev/guide/rolldown)) para Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) usa [SWC](https://swc.rs/) para Fast Refresh

## Compilador do React

O React Compiler está habilitado neste template. Veja [esta documentação](https://react.dev/learn/react-compiler) para mais informações.

Observação: isso impactará o desempenho de desenvolvimento e de build do Vite.

## Expandindo a configuração do ESLint

Se você está desenvolvendo uma aplicação de produção, recomendamos atualizar a configuração para habilitar regras de lint com reconhecimento de tipos:

```js
export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...

      // Remove tseslint.configs.recommended and replace with this
      tseslint.configs.recommendedTypeChecked,
      // Alternatively, use this for stricter rules
      tseslint.configs.strictTypeChecked,
      // Optionally, add this for stylistic rules
      tseslint.configs.stylisticTypeChecked,

      // Other configs...
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])
```

Você também pode instalar [eslint-plugin-react-x](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-x) e [eslint-plugin-react-dom](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-dom) para regras específicas do React:

```js
// eslint.config.js
import reactX from 'eslint-plugin-react-x'
import reactDom from 'eslint-plugin-react-dom'

export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...
      // Enable lint rules for React
      reactX.configs['recommended-typescript'],
      // Enable lint rules for React DOM
      reactDom.configs.recommended,
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])
```

---

# DT Money (EN)

Overview
- React application for personal finance, built with Vite and TypeScript.
- Ready for fast development, configured linting, and optional mock API.

Tech Stack
- React 19, Vite 7, TypeScript 5, Styled Components, Axios, React Hook Form, Zod.

Prerequisites
- Node.js 18+ and npm 9+.

Installation
- Install dependencies:

```bash
npm install
```

Scripts
- Development (Vite):

```bash
npm run dev
```

- Mock API (json-server on port 3333):

```bash
npm run dev:server
```

- Production build:

```bash
npm run build
```

- Build preview:

```bash
npm run preview
```

- Linting and fixes:

```bash
npm run lint
npm run lint:fix
```

Environment Variables
- If needed, create .env and .env.example with placeholders. Do not commit real values.

## Vite Template Reference (EN)

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is enabled on this template. See [this documentation](https://react.dev/learn/react-compiler) for more information.

Note: This will impact Vite dev & build performances.

## Expanding the ESLint configuration

If you are developing a production application, we recommend updating the configuration to enable type-aware lint rules:

```js
export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...

      // Remove tseslint.configs.recommended and replace with this
      tseslint.configs.recommendedTypeChecked,
      // Alternatively, use this for stricter rules
      tseslint.configs.strictTypeChecked,
      // Optionally, add this for stylistic rules
      tseslint.configs.stylisticTypeChecked,

      // Other configs...
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])
```

You can also install [eslint-plugin-react-x](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-x) and [eslint-plugin-react-dom](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-dom) for React-specific lint rules:

```js
// eslint.config.js
import reactX from 'eslint-plugin-react-x'
import reactDom from 'eslint-plugin-react-dom'

export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...
      // Enable lint rules for React
      reactX.configs['recommended-typescript'],
      // Enable lint rules for React DOM
      reactDom.configs.recommended,
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])
```
