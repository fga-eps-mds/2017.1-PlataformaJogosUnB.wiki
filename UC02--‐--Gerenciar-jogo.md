### 1 - Descrição
<p align="justify">
Este caso de uso é destinado ao usuário administrador que quer gerenciar os jogos da plataforma. Permite o usuário administrador cadastrar, atualizar e excluir jogos da plataforma.  
</p>

### 2 - Atores
Administrador.

### 3 - Condições

#### 3.1 - Pré-condições
<p align="justify">
Caso o usuário administrador queira atualizar, adicionar ou excluir um jogo, é necessário que o mesmo esteja logado no sistema.
</p>

#### 3.2 - Pós-condições

Ao final desse caso de uso, o jogo deverá ter sido devidamente inserido, atualizado ou deletado da plataforma.

### 4 - Fluxo de Eventos

#### 4.1 - Fluxo Principal
<p align="justify">
O fluxo principal inicia quando o usuário administrador seleciona a opção *'Games'*, que o direcionará para a página de gerenciamento dos jogos.
</p>

1. O sistema lista os jogos registrados, se houver.
2. O usuário seleciona a opção *'Adicionar Game'*. [FA01, FA02]
3. O usuário preenche todos os campos. [[RN01]](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Regras_de_Negocio)
4. O usuário clica no botão *'Salvar'*.
5. O sistema valida os dados. [FE01][FE02]
6. O sistema retorna mensagem de sucesso ao usuário.
7. O sistema salva o jogo e redireciona o usuário para a página de gerenciamento dos jogos.
8. O caso de uso se encerra.

#### 4.2 - Fluxos Alternativos

##### [FA01] - Excluir jogo.
1. O usuário seleciona o jogo que deseja excluir.
2. Usuário seleciona a opção 'Remover games selecionados'.
3. O usuário recebe uma mensagem de confirmação de exclusão do jogo, com um resumo das informações a serem excluídas.
4. O usuário pode **confirmar** a exclusão, clicando no botão *'Sim, tenho certeza'* ou **cancelar** a exclusão clicando no botão *'Não, me leve de volta'*.
5. Caso o usuário confirme a exclusão, o sistema exclui o jogo e redireciona o usuário para a página de gerenciamento dos jogos. Caso o usuário cancele a exclusão, o sistema redireciona o usuário para a página de gerenciamento dos jogos.
6. O caso de uso é encerrado.

##### [FA02] - Atualizar jogo.
1. O usuário seleciona o jogo que irá editar.
2. O sistema abre a página do jogo com os campos preenchidos.
3. O usuário altera os dados do jogo. [[RN01]](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Regras_de_Negocio)
4. O usuário seleciona a opção para salvar as informações, clicando no botão *'Salvar'*
5. O sistema valida as informações inseridas. [FE01][FE02]
6. O sistema salva o jogo com as novas informações e redireciona o usuário para a página de gerencimento dos jogos.
7. O caso de uso é encerrado.

#### 4.3 - Fluxo de Exceção

##### [FE01] - Campo em branco
<p aling="justify">
No passo 5 do fluxo principal ou no passo 5 do [FA02], o usuário preenche os campos requisitados, e deixa em branco algum campo obrigatório. O sistema retorna ao passo de preenchimento dos campos do respectivo fluxo, e informa mensagem de obrigatoriedade do campo.
</p>

##### [FE02] - Dado inválido

<p aling="justify">
No passo 5 do fluxo principal ou no passo 5 do [FA02], o usuário preenche algum campo com um valor inválido. O sistema retorna ao passo de preenchimento dos campos do respectivo fluxo, e informa mensagem de invalidade do valor inserido.
</p>
