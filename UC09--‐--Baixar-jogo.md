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
O download do jogo é inicado.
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

##### [FA01] - Cancelar download.

1. O jogador clica no botão 'cancelar'.
2. O download não inicia.
3. O caso de uso é encerrado.


#### 4.3 Fluxo de Exceção
##### [FE01] - O download falha.

O download não é completado.

### 5 - Regras de Negócio
##### [RN01] - Dados de login

| Nome do campo                   | Formato         | Obrigatoriedade      |   
|:-------------------------------:|:---------------:|:--------------------:|
| Pacote com instalador Windows   | Extensão ".exe" | Sim                  |
| Pacote com instalador Linux     | Extensão ".deb" | Sim                  |
| Pacote com instalador MacOS     | Extensão ".app" | Sim                  |
