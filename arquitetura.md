| Data | Versão | Descrição | Autores |
|:----:|:------:|:---------:|:-------:|
|22/06/2017|1.0|Explicando a adaptação da arquitetura da aplicação|Artur Bersan|
    
## Sumário

[1. Introdução](#1-introdu%C3%A7%C3%A3o)

[2. Representação da arquitetura](#2-representa%C3%A7%C3%A3o-da-arquitetura)

### 1. Introdução

<p align="justify">Este documento apresenta a arquitetura do sistema, fazendo um comparativo entre as mudanças aplicadas a nível arquitetural da aplicação. Na primeira release foi planejado utilizar o padrão do Django MTV como o explicado no documento [ Arquitetura Primeira Release ](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Documento-de-Arquitetura) já com o a biblioteca React.js, mas a equipe ainda não tinha a arquitetura madura sobre como a biblioteca iria ser aptada para o projeto.

### 2. Representação da Arquitetura

<p align="justify">Houve uma substituição da camada Templetes do MTV do Django para o uso da biblioteca React.js utilizando a pasta [frontend](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/frontend) para esse fim.

O MTV do Django agora será estruturado da seguinte maneira:  

- Model
- Frontend
- View

Não seguindo dessa maneira, a estrutura padrão da arquitetura MTV padrão do Django.

A seguir será apresentado umas imagem que representa a arquitetura do sistema:


**Imagem com Arquitetura**