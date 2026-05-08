# Catálogo de Filmes (TMDB API) 🎬

Este é um projeto web desenvolvido com [Next.js](https://nextjs.org), React e TypeScript, construído com o objetivo de consumir a API do [The Movie Database (TMDB)](https://www.themoviedb.org/) para visualizar um catálogo de filmes.

## 🚀 Funcionalidades

- Listagem de decofbertas e filmes em destaque.
- Exibição em formato de cards detalhados contendo pôster, título e um sistema de classificação visual por estrelas.
- Indicador de loading integrado da biblioteca `react-loading-indicators`.

## 🛠️ Tecnologias Utilizadas

- **[Next.js](https://nextjs.org/)** (com App Router)
- **[React](https://reactjs.org/)**
- **[TypeScript](https://www.typescriptlang.org/)**
- **[Axios](https://axios-http.com/)** (Para integração e consumo da API Rest)
- **[Sass (SCSS)](https://sass-lang.com/)** e **Tailwind CSS** (Estilização da interface)

## ⚙️ Como executar o projeto localmente

Certifique-se de ter o [Node.js](https://nodejs.org/) instalado em seu ambiente.

1. Faça o clone deste repositório:

```bash
git clone https://github.com/jotap1101/tmdb-api-test-with-react-and-typescript.git
```

2. Acesse a pasta do diretório:

```bash
cd tmdb-api-test-with-react-and-typescript
```

3. Instale as dependências executando o comando da sua ferramenta de pacotes de preferência:

```bash
npm install
# ou
yarn install
# ou
pnpm install
```

4. Após a instalação, inicialize o servidor de desenvolvimento:

```bash
npm run dev
# ou
yarn dev
# ou
pnpm dev
```

5. Abra o link [http://localhost:3000](http://localhost:3000) no seu navegador para ver o projeto funcionando.

> **⚠️ Nota de configuração:**
> Não é necessário criar nem configurar nenhum arquivo `.env` local. A `API Key` do TMDB foi incluída e injetada diretamente de forma estática no arquivo do axios, a fim de simplificar e agilizar os testes iniciais na execução da aplicação.

## 📂 Estrutura do Projeto

Os arquivos principais estão concentrados dentro do diretório `src/`:

- `/src/app/`: Rotas raiz globais e o page layout do NextJS.
- `/src/components/`: Componentes modulares, como a Navbar, o painel Movie-List, o Movie-Card isolado e as classificações por estrela (Star-Rating).
- `/src/types/`: Interfaces e definições globais do TypeScript baseadas no retorno dos dados fornecido pelo TMDB.
