# Arquitetura do Backend

## 1. Introdução

Este documento é responsável pela apresentação da estrutura do backend da plataforma de jogos UnBGames com o objetivo de esclarecer a arquitetura da aplicação.

## 2. Tecnologias utilizadas no backend

<a href="https://www.python.org/"><img src="https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnb/wiki/imagem/tecnologia/python.png" width=150 height=100></img></a>
<a href="https://www.djangoproject.com/"><img src="https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnb/wiki/imagem/tecnologia/django.png" width=150 height=100></img></a>
<a href="https://docs.pytest.org/en/latest/"><img src="https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnb/wiki/imagem/tecnologia/pytest.png" width=150 height=100></img></a>
<a href="http://www.django-rest-framework.org/"><img src="https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnb/wiki/imagem/tecnologia/djangorest.png" width=150 height=100></img></a>
<a href="https://www.postgresql.org/"><img src="https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnb/wiki/imagem/tecnologia/postgresql.png" width=150 height=100></img></a>
<a href="https://www.sqlite.org/"><img src="https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnb/wiki/imagem/tecnologia/sqlite.png" width=150 height=100></img></a>

## 3. Diagrama de Pacote

<a><img src="https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnb/wiki/imagem/classdiagramr2.png"></img></a>

##### As mudanças mais significativas que mudarão desde a release 1 são:
- A classe Credit foi criada e substituiu a classe Developer. A aplicação agora consegue dar os créditos aos contribuintes de acordo com as suas respectivas especialidades: desenvolvedor, design, musico.
- A classe Bug deixou de existir pois foi implementada através de um form do django.

## 4. Estrutura das pastas

- core
- game
- information
- media
- public
- templates

### 4.1. Distinções das Pastas

|Pasta|Função|
|---|------|
|core| A central responsável para munir em recursos os demais app's |
|game| App django responsável por toda a aplicação relacionada aos jogos |
|informations| App django responsável por toda a aplicação relacionada as informações |
|media| App django responsável por toda a aplicação relacionada as midias|
|templates| Contém a única pagina do jogo da aplicação Single Page responsável por importar as demais páginas|
