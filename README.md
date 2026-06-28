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
