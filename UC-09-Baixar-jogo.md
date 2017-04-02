### 1 - Descrição

<p aligin="justify">
Esse caso de uso detalha as etapas para executar o download de um jogo por na plataforma.
</p>

### 2 - Atores 

Jogador.
### 3 - Condições

#### 3.1 - Pré-Condições

<p align="justify">
O jogador deve estar na página do jogo.
</p>

#### 3.2 - Pós-Condições

<p align="justify">
Ao final do caso de uso o pacote com o jogo deverá estar salvo no computador.
</p> 

### 4 - Fluxo de Eventos 
#### 4.1 - Fluxo Principal

<p align="justify">
O fluxo principal inicia quando o usuário administrador abre a página do site.
</p>

1. O jogador clica no botão baixar jogo.
2. O sistema realiza a verificação de vírus no pacote. [FE01]
3. O download é realizado e o jogo é salvo no computador do usuário.[FE02]
4. O caso de uso é encerrado.

#### 4.2 - Fluxos Alternativos

##### [FA01] - Baixar mesmo com vírus no pacote.
1. O jogador clica no botão de baixar o jogo, mesmo com o aviso sobre o pacote infectado.
2. O download é realizado e o jogo é salvo no computador do usuário.
3. O caso de uso é encerrado. 


#### 4.3 Fluxo de Exceção
##### [FE01] - Vírus detectado no pacote.

<p align="justify">
Uma mensagem de aviso informando a existência de vírus aparece e o jogador seleciona a opção de não baixar o jogo. [FA01]
</p>

##### [FE02] - O download falha.
O download não é completado e o jogo não é salvo no computador do jogador.

### 5 - Regras de Negócio
##### [RN01] - Dados de login

| Nome do campo                   | Formato         | Obrigatoriedade      |   
|:-------------------------------:|:---------------:|:--------------------:|
| Pacote com instalador Windows   | Extensão ".exe" | Sim                  |
| Pacote com instalador Linux     | Extensão ".deb" | Sim                  |
| Pacote com instalador MacOS     | Extensão ".app" | Sim                  |