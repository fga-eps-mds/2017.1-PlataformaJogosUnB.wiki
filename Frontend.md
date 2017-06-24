# Arquitetura do Frontend

## 1. Introdução

Este documento é responsável pela apresentação da estrutura do frontend da plataforma de jogos unbgames com o objetivo de esclarecer a arquitetura da aplicação.

## 2. Tecnologias utilizadas

<a href="https://facebook.github.io/react/"><img src="https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnb/wiki/imagem/tecnologia/react.png" width=150 height=100></img></a>
<a href="https://facebook.github.io/jest/docs/tutorial-react.html"><img src="https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnb/wiki/imagem/tecnologia/jest.png" width=150 height=100></img></a>

- React (Biblioteca JavaScript)
- Jest(Ferramenta de teste)

## 3. Estrutura das pastas

- tests
- assets
- jest_0
- node_modules
- public

## 3.1. Distinções das Pastas

|Pasta|Função|
|---|------|
|tests| Responsável pelo armazenamento de arquivos de test do frontend |
|assets| Armazena todo os componentes do React e renderiza toda a parte visual do site |
|jest_0| Dependências da ferramenta de teste Jest |
|node_modules| Diretório de armazenamento de pacotes node instalados contextualizado ao que a plataforma requer|
|public| Responsável pelo armazenamento das mídias|

## 4. Estrutura dos Arquivos de configurações

- package-lock.json
- package.json
- semantic-fix.js
- webpack-stats.json
- webpack.config.js

## 4.1. Distinções dos arquivos

|Arquivo|Função|
|---|------|
|package-lock.json| Gerado automaticamente para todas as operações onde o npm modifica a árvore node_modules ou package.json Descreve em uma única representação através de uma árvore de dependências, de modo que os companheiros de equipe, implantações e integração contínua garantam instalar exatamente as mesmas dependências|
|package.json| Gerenciador de pacotes npm instalados localmente|
|semantic-fix.js| Serve para instalar o less do Semantic UI|
|webpack-stats.json| Contém informações sobre cada módulo incluído na sua compilação|
|webpack.config.js| Contém as configurações do webpack |

## 5. Estrutura do Assets

- components
- layout
- pages
- resources
- routes

## 5.1 Distinções do Assets
|Pasta|Função|
|---|------|
|components| Responsável por armazenar os componentes que exercem busca no banco e são dinâmicos |
|layout| Contém componentes genéricos que não exercem busca no banco |
|pages| Armazena todas as páginas da aplicação |
|resources| Recurso da plataforma de puxar e inserir dados no banco |
|routes| Contém as rotas que afetar quais são as url's do site|
