# DevCripto — Consulta de Criptomoedas

Aplicação web desenvolvida com **React, TypeScript e Vite** para consulta de informações sobre criptomoedas, utilizando a CoinCap API.

O projeto foi desenvolvido como parte da **Formação em Desenvolvimento Web Fullstack**, com foco na aplicação prática de conceitos de desenvolvimento frontend, integração com APIs externas e organização de código.

## Objetivo do projeto

Consolidar conhecimentos de React e TypeScript por meio de uma aplicação prática, explorando integração com serviços externos, gerenciamento de estados, navegação, tipagem de dados e organização de código.

## Demonstração

Acesse a aplicação publicada: https://react-criptomoedas.vercel.app/

## Tecnologias

- **React 19** - construção da interface e desenvolvimento baseado em componentes.
- **TypeScript** - tipagem estática e maior segurança no desenvolvimento.
- **React Router** - gerenciamento de rotas e navegação entre páginas.
- **Tailwind CSS** - estilização e construção de interface responsiva.
- **Vite** - ambiente de desenvolvimento e build.
- **CoinCap API** - integração e consumo de dados externos.

## Competências técnicas demonstradas

- Desenvolvimento de interfaces com React e TypeScript.
- Criação e organização de componentes reutilizáveis.
- Consumo de APIs REST utilizando Fetch API.
- Gerenciamento de estados e efeitos colaterais com Hooks do React.
- Navegação entre páginas e utilização de parâmetros de URL.
- Implementação de pesquisa e paginação de resultados.
- Tratamento de erros e estados de carregamento.
- Utilização de `AbortController` para cancelamento de requisições.
- Organização do código por responsabilidades, com separação entre páginas, serviços, tipos, constantes e utilitários.

## Funcionalidades

- **Listagem de criptomoedas:** exibição de nome, símbolo e ícone.
- **Informações de mercado:** capitalização de mercado, preço, volume negociado e variação percentual em 24 horas.
- **Pesquisa:** consulta de criptomoedas por nome ou termo informado, utilizando parâmetros da URL.
- **Paginação:** carregamento progressivo dos resultados.
- **Detalhes:** página individual com informações da criptomoeda selecionada.
- **Formatação de dados:** apresentação de valores numéricos em formatos adequados para leitura.
- **Feedback visual:** indicação de variações positivas e negativas do mercado.
- **Responsividade:** interface adaptável a diferentes tamanhos de tela.
- **Tratamento de estados:** apresentação de carregamento, resultados vazios e erros de requisição.

## Organização do projeto

A estrutura de pastas busca manter as responsabilidades separadas e facilitar a manutenção e evolução da aplicação.

```text
src/
├── assets/
├── components/
├── constants/
├── errors/
├── pages/
├── routes/
├── services/
├── types/
└── utils/
```

## Configuração e instalação

**1. Clone o repositório**

```bash
git clone https://github.com/pixwell/react-criptomoedas.git
```

**2. Acesse a pasta**

```bash
cd react-criptomoedas
```

**3. Instale as dependências**

```bash
npm install
```

**4. Configure a chave da API**

Crie um arquivo `.env` na raiz do projeto:

```env
VITE_COINCAP_API_KEY=sua_chave_de_api
```

A chave pode ser obtida na plataforma da [CoinCap API](https://coincap.io/).

**5. Execute a aplicação**

```bash
npm run dev
```

## Scripts disponíveis

| Comando | Descrição |
|---|---|
| `npm run dev` | Inicia o servidor de desenvolvimento. |
| `npm run build` | Verifica os tipos TypeScript e gera a versão de produção. |
| `npm run preview` | Executa uma prévia da versão de produção. |
| `npm run lint` | Executa a análise estática do código com ESLint. |
