### Suíte de teste de validação de dados


#### TC01 - Campo "selecionar arquivo" do pacote válido
 - **Descrição:** Nesse caso de teste é verificado se o campo de selecionar o arquivo do pacote foi preenchido corretamente pelo usuário.
 - **Pré-condições:** Usuário estar logado como administrador
 - **Pós-condições:** São mostrados nome e extensão do arquivo selecionados.
 - **Dados necessários:** Não se aplica
 - **Resultados:** Não se aplica.

----------

#### TC02 - Campo "selecionar arquivo" em branco
 - **Descrição:** Nesse caso de teste o usuário não adiciona o arquivo do pacote.
 - **Pré-condições:** Campo de adicionar pacote em branco.
 - **Pós-condições:** O sistema apresenta uma mensagem de erro informando que nenhum arquivo foi selecionado e o campo é obrigatório.  
 - **Dados necessários:** Não se aplica
 - **Resultados:** Não se aplica.

----------


#### TC03 - Campo "Game" válido
 - **Descrição:** Nesse caso de teste é verificado se o usuário selecionou o game ao qual deseja adicionar o pacote.
 - **Pré-condições:** Usuário selecionar um jogo.
 - **Pós-condições:** O jogo é selecionado e a opção de editar é habilitada
 - **Dados necessários:** Não se aplica.
 - **Resultados:** Não se aplica.

----------

#### TC04 - Campo "Game" em branco
 - **Descrição:** Nesse caso de teste o usuário não adiciona um jogo
 - **Pré-condições:** Usuário não seleciona e não adiciona nenhum jogo ao qual deseja acrescentar o pacote
 - **Pós-condições:** O sistema apresenta uma mensagem de erro informando que o campo é obrigatório.
 - **Dados necessários:** Não se aplica
 - **Resultados:** Não se aplica.

----------

#### TC05 - Campo "Platform" em branco
 - **Descrição:** Neste caso de teste a plataforma não foi criada e o campo está em branco.
 - **Pré-condições:** Usuário não preenche o campo plataforma
 - **Pós-condições:** O sistema não permite com que o usuário crie um pacote sem que sua plataforma seja adicionada.
 - **Dados necessários:** Não se aplica.
 - **Resultados:** Não se aplica.

----------

#### TC06 - Campo "Platform" válido
 - **Descrição:** Neste caso de teste a plataforma está criada e foi selecionada pelo usuário
 - **Pré-condições:** Usuário possui uma opção de plataforma para selecionar
 - **Pós-condições:** A plataforma é selecionada
 - **Dados necessários:** Não se aplica.
 - **Resultados:** Não se aplica.
