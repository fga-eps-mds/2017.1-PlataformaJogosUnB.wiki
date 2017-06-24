# Arquitetura do Backend

## 1. Introdução

Este documento é responsável pela apresentação da estrutura do backend da plataforma de jogos UnBGames com o objetivo de esclarecer a arquitetura da aplicação.

## Tecnologias utilizadas no backend

<a href="https://www.python.org/"><img src="https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnb/wiki/imagem/tecnologia/python.png" width=150 height=100></img></a>
<a href="https://www.djangoproject.com/"><img src="https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnb/wiki/imagem/tecnologia/django.png" width=150 height=100></img></a>
<a href="https://docs.pytest.org/en/latest/"><img src="https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnb/wiki/imagem/tecnologia/pytest.png" width=150 height=100></img></a>
<a href="http://www.django-rest-framework.org/"><img src="https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnb/wiki/imagem/tecnologia/djangorest.png" width=150 height=100></img></a>

### Banco de dados  
- Produção
<a href="https://www.postgresql.org/"><img src="https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnb/wiki/imagem/tecnologia/postgresql.png" width=150 height=100></img></a>

- Desenvolvimento
<a href="https://www.sqlite.org/"><img src="https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnb/wiki/imagem/tecnologia/sqlite.png" width=150 height=100></img></a>

## Diagrama de classe

<img src="https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnb/wiki/imagem/classdiagramr2.png"</img>
<a href="https://www.sqlite.org/"><img src="https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnb/wiki/imagem/classdiagramr2.png" width=150 height=100></img></a>
## 2. Estrutura das pastas

- core
- game
- information
- media
- public
- templates

## 2.1. Distinções das Pastas

|Pasta|Função|
|---|------|
|core| A central responsável para munir em recursos os demais app's |
|game| App django responsável por toda a aplicação relacionada aos jogos |
|informations| App django responsável por toda a aplicação relacionada as informações |
|media| App django responsável por toda a aplicação relacionada as midias|
|templates| Contém a única pagina do jogo da aplicação Single Page responsável por importar as demais páginas|

## 3. Estrutura dos Arquivos de configurações

- package-lock.json
- package.json
- semantic-fix.js
- webpack-stats.json
- webpack.config.js

## 3.1. Distinções dos arquivos

|Arquivo|Função|
|---|------|
|package-lock.json| Gerado automaticamente para todas as operações onde o npm modifica a árvore node_modules ou package.json Descreve em uma única representação através de uma árvore de dependências, de modo que os companheiros de equipe, implantações e integração contínua garantam instalar exatamente as mesmas dependências|
|package.json| Gerenciador de pacotes npm instalados localmente|
|semantic-fix.js| Serve para instalar o less do Semantic UI|
|webpack-stats.json| Contém informações sobre cada módulo incluído na sua compilação|
|webpack.config.js| Contém as configurações do webpack |



