| Data | Versão | Descrição | Autores |
|:----:|:------:|:---------:|:-------:|
|22/06/2017|1.0|Explicando a adaptação da arquitetura da aplicação|Artur Bersan|
|24/06/2017|1.0|Revisão|Varley Silva|    
## Sumário

[1. Introdução](#1-introdu%C3%A7%C3%A3o)

[2. Representação da arquitetura](#2-representa%C3%A7%C3%A3o-da-arquitetura)

### 1. Introdução

<p align="justify">Este documento apresenta a arquitetura do sistema, fazendo um comparativo entre o que foi feito na primeira release e o que foi adotado para a R2. Na primeira release foi planejado utilizar o padrão do Django, o MTV, como elucidado no documento de: <a href="http://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Documento-de-Arquitetura">Documento de Arquitetura</a>. Já na segunda release foi acordado entre o time a adoção do React, uma biblioteca em javascript para criar a interface do usuário.

### 2. Representação da Arquitetura Atual

<p align="justify"> O react será utilizado em nossa arquitetura substituindo o papel do template na arquitetura MTV. Ele será executado no browser do cliente, o cliente faz uma solicitação no template (React) e assim uma API Hashing pega uma classe (atributos e afins), transforma num arquivo JSON e depois envia para o back-end (Django).
Logo para melhor organização dentro do projeto dividimos tudo relacionado a Model e View numa pasta "backend" e tudo relacionado ao React numa pasta chamada "Frontend".

O MTV do Django agora será estruturado da seguinte maneira:  

- Model ("backend")
- React ("frontend")
- View ("backend")

A seguir será apresentado umas imagem que representa a arquitetura do sistema:

![Representação da Arquitetura na R2](/imagem/tecnologia/arquitetura-2.png)
<img src="/imagem/tecnologia/arquitetura-2.png">
<center><strong>Imagem 1 - </strong> Representação da arquitetura que será adotada no projeto </center>
<img src="https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnb/wiki/imagem/tecnologia/arquitetura-2.png" ></img>

#### 2.1 Visão lógica

![Diagrama da lógica de visão](/imagem/tecnologia/diagrama-requisicao.png)
<center><strong>Imagem 2 - </strong> Representação da arquitetura que será adotada no projeto </center>



