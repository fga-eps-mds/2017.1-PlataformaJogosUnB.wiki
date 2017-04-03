### 1 - Descrição

<p align="justify">
Esse caso de uso descreve as ações tomadas por um jogador na plataforma ao explorar um jogo existente e seus respectivo conteúdo (imagens, vídeos, trilha sonora) e informações.
</p>

### 2 - Atores 

<p align="justify">
Jogador.
</p>

### 3 - Condições

#### 3.1 - Pré-Condições
<p align="justify">
O jogador deve estar na página principal.
</p>

#### 3.2 - Pós-Condições
<p align="justify">
Ao final do caso de uso o jogador terá visualizado o conteúdo disponível de um jogo.
</p> 

### 4 - Fluxo de Eventos

#### 4.1 - Fluxo Principal
<p align="justify">
O fluxo principal inicia quando o jogador abre a página do site.
</p>
1. O jogador visualiza os jogos disponíveis na plataforma.
2. O jogador clica em um jogo. 
3. Outra página é aberta e o jogador visualiza as informações e o conteúdo do jogo. [FA01][Inclui UC09 - Baixar Jogo].
4. O caso de uso é encerrado.

#### 4.2 - Fluxos Alternativos

##### [FA01] - Baixar mídia do jogo
1. O jogador clica em baixar o pacote com a mídia do jogo.
2. O download é realizado e o pacote é salvo no computador do usuário. [FE01][FE02]
3. O caso de uso é encerrado.
 
##### [FA02] - Baixar mesmo com vírus no pacote.
1. O jogador clica no botão de baixar a mídia, mesmo com o aviso sobre o pacote infectado.
2. O download é realizado e o pacote é salvo no computador do usuário.
3. O caso de uso é encerrado. 


#### 4.3 - Fluxo de Exceção

##### [FE01] - Vírus detectado no pacote.
<p align="justify">
Uma mensagem de aviso informando a existência de vírus aparece e o jogador seleciona a opção de não baixar o pacote com a mídia do jogo. [FA02]
</p>

##### [FE02] - O download falha.
<p align="justify">
O download não é completado e o pacote com a mídia do jogo não é salvo no computador do jogador.
</p>