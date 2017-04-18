### 1 - Descrição
<p aligin="justify">
Esse caso de uso detalha as etapas para executar o download de um jogo da plataforma.
</p>

### 2 - Atores

Jogador.

### 3 - Condições

#### 3.1 - Pré-Condições
<p align="justify">
O jogador deve estar na página de visualização de um jogo.
</p>

#### 3.2 - Pós-Condições
<p align="justify">
Ao final do caso de uso o pacote com o jogo deverá estar salvo no computador.
</p>

### 4 - Fluxo de Eventos
#### 4.1 - Fluxo Principal
<p align="justify">
O fluxo principal inicia quando o usuário visualiza um jogo.
</p>

1. O jogador clica no botão 'baixar jogo' do OS desejado.
2. Uma janela aparece com as opções, cancelar e salvar arquivo.[FA01]
3. O usuário clica no botão 'salvar aquivo'.
4. O download é iniciado.
5. O caso de uso é encerrado.

#### 4.2 - Fluxos Alternativos

##### [FA01] - Baixar mesmo com vírus no pacote.
1. O jogador clica no botão de baixar o jogo, mesmo com o aviso sobre o pacote infectado.
2. O download é realizado e o jogo é salvo no computador do usuário.
3. O caso de uso é encerrado.

#### 4.3 Fluxo de Exceção
##### [FE01] - O download falha.

O download não é completado.

##### [FE02] - O download falha.
O download não é completado e o jogo não é salvo no computador do jogador.
